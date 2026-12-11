---
title: Key-Value Storage in Cloudflare Workers
date: "2026-12-09T10:00:00.000Z"
description: An introduction to Cloudflare's key-value storage for Workers
---

Cloudflare is my favorite application deployment platform. I've written about it [a](https://blog.master.dev/introduction-to-cloudflare-workers-for-web-apps/) [few](https://blog.master.dev/cloudflare-workers-and-hyperdrive-with-tanstack-start/) [times](https://blog.master.dev/durable-objects-on-cloudflare/) in the past.

In short, it provides a serverless primitive called "Workers" to serve your web app, similar to AWS Lambda—except much better. Cloudflare Workers run on V8 isolates, which have extremely low latency, and spin up quickly, with substantially less of the cold start cost Lambda is known for.

The posts linked above introduced Workers, along with the closely related Durable Objects, and some other goodies like Cloudflare's database connector, Hyperdrive.

Cloudflare offers many other features and services, and this post is about one of their simpler but highly useful ones: key-value storage.

Let's get started.

## KV storage

Cloudflare's KV storage is a globally available, low-latency storage mechanism. You provide a key, and it quickly fetches the value you've saved under that key. In my testing cached reads reliably took single-digit ms time. Cold reads were naturally slower, but still high double-digit.

There's also an API to save values under a key, optionally with an expiration time. Saving is much more time-consuming than reading, but you hopefully won't need to block on saving operations—and we'll look at a trick you should use to make sure you keep your worker alive until the save is complete.

But these fast read times come at a tradeoff: eventual consistency. Writes, updates and deletes can [take up to 60 seconds](https://developers.cloudflare.com/kv/concepts/how-kv-works#performance) to propagate globally throughout Cloudflare's storage network—though they'll usually be visible and updated immediately in the same region where the mutation is made (although reads can choose to cache values for longer, depending on the cacheTtl values passed).

So be careful about using this tool for use cases which require strong consistency or transactional guarantees.

## Installation

Your agent will likely set up everything you need, but if you're curious, there's a Wrangler command you can run to create a KV namespace

```bash
npx wrangler kv namespace create KV_AUTH
```

which returns this amazingly clear response

```bash
 ⛅️ wrangler 4.158.0
────────────────────
Resource location: remote

🌀 Creating namespace with title "KV_AUTH"
✨ Success!
To access your new KV Namespace in your Worker, add the following snippet to your configuration file:
{
  "kv_namespaces": [
    {
      "binding": "KV_AUTH",
      "id": "d468944f549b4ddcbe28d45350910118"
    }
  ]
}
? Would you like Wrangler to add it on your behalf? › (Y/n)
```

Go ahead and hit Y, keep the default binding name, and your Wrangler configuration file should be updated

![Wrangler updated](/cloudflare_kv/img1.jpg)

Refresh your Cloudflare types with

```bash
npx wrangler types
```

And just like that, your env object should now have a KV_AUTH value with the KV API. Let's take a look.

## Our use case

For my side projects I typically bypass the assigned, unique user ID auth libraries like Better Auth create, and instead use the underlying OAuth provider's (ie Google) accountId. This isn't the best idea, since different providers could _theoretically_ have identical identifiers for different users, but for a side project that only uses Google auth, it's good enough, and it has the happy side effect of allowing you to change auth libraries easily, which I've experienced when moving from next-auth to Auth.js, and eventually to Better Auth.

This means I'm constantly looking up the correct userId from my auth database. KV storage is a perfect, fast alternative to read those values.

### Reading values

When a user logs in, I need their userId, which I add to my web app's context. The session object Better Auth creates has a user object with an id, but again, that's the assigned, unique userId; I want the underlying Google account id.

I can hopefully retrieve it from KV storage like so

```ts
let userId: string | null = await env.KV_AUTH.get(kvUserAccountKey(session.user.id), { cacheTtl: 60 });
```

Note the `cacheTtl` property. This tells Cloudflare how long to cache this value for. If you omit it, the default is 60 seconds; if you choose to provide it, the _minimum_ value is 30 seconds. In this case, I'm keeping the explicit minute. While the data do not change, and a higher value might seem sensible, it's worth remembering that even negative lookups are subject to this same cache expiration.

So if I look up a user who I haven't cached this value for, yet, and get null back, that same `cacheTtl` will apply to that null result. We do immediately set the value with `put`. This value will usually be visible in the same geographic Cloudflare location immediately, and may take up to a minute elsewhere.

But an occasional cold read from actual storage—with the concomitant database query—is usually an acceptable tradeoff for caching like this.

When the value we read above is `null`, I query my underlying database

```ts
if (!userId) {
  const [loggedInAccount] = await db.select().from(account).where(eq(account.userId, session.user.id));

  userId = loggedInAccount.accountId;

  // TODO: save the id in KV storage for next time
}
```

This kind of caching on a value which does not change is a perfect use case for KV storage.

### Saving in KV storage

Obviously we want to save the queried value into KV storage for next time, to avoid the database query. And for that, we use `env.KV_AUTH.put`.

This is a much slower operation than reading, so make sure you don't `await` it unless necessary. If you're saving your user's account settings, you probably want to `await` it so you can tell the user the operation succeeded. But in this case, for a value that's just being cached optimistically for performance, we can just fire and forget.

But we want to ensure that the worker itself stays alive long enough for the save to finish.

For that, Cloudflare has the `waitUntil` helper. We'll import it

```ts
import { waitUntil } from "cloudflare:workers";
```

and then wrap the call to `put`:

```ts
if (!userId) {
  // ...

  waitUntil(
    env.KV_AUTH.put(kvUserAccountKey(session.user.id), loggedInAccount.accountId, {
      expirationTtl: 60 * 60 * 24 * 30,
    }),
  );
}
```

The `expirationTtl` setting tells Cloudflare how long to keep this value in its distributed storage. Again, these data do not change, so we'll keep it around for a full month.

### Saving limitations

Cloudflare limits you to one write per second, per KV key. This isn't really a problem for us: we only write the value when we encounter a cache miss, and if a user makes two requests in immediate succession, before any value has been cached, and also before the first write becomes visible, then one of those writes failing won't really affect anything serious.

But this does illustrate an important limitation with KV storage: it's not suitable for rapidly changing values.

### Deleting

Unsurprisingly, our env.KV_AUTH object also has a `delete` method for removing items from our KV storage. We didn't need it in this case, but it's there if you do.

## Other use cases

There's many other use cases KV storage is useful for. Basically anything you want looked up quickly, via a simple key, for which eventual consistency is acceptable. This use case was a bit uncommon, but hopefully it was more interesting than the canonical caching, or user configuration examples every other introduction would use.

## Wrapping up

KV storage in Cloudflare is a nice quality of life feature for Worker-based web apps (and Durable Objects). Having a way to quickly look up state in an otherwise serverless environment can come in handy. Keep it in mind for the next time you have a use case that fits.

Happy coding!
