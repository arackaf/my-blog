---
title: Key-value Storage in Cloudflare Workers
date: "2026-12-09T10:00:00.000Z"
description: An introduction to Cloudflare's key-value storage for workers
---

Cloudflare is my favorite application deployment platform. I've written about it [a](https://blog.master.dev/introduction-to-cloudflare-workers-for-web-apps/) [few](https://blog.master.dev/cloudflare-workers-and-hyperdrive-with-tanstack-start/) [times](https://blog.master.dev/durable-objects-on-cloudflare/) in the past.

In short, it provides a serverless primitive called "Workers" to serve your web app, similar to AWS Lambda—except much better. Cloudflare Workers run off V8 isolates, which have extremely low latency, and spin up quickly, without the cold start cost Lambda is known for.

The posts linked above introduced Workers, along with the closely related Durable Objects, and some other goodies like Cloudflare's database connector, Hyperdrive.

Cloudflare offers many other features and services, and this post is about one of their simpler, but highly useful ones: Key Value storage.

## KV storage

Cloudflare's KV storage is a globally available, low-latency storage mechanism. You provide a key, and it quickly fetches the value you've saved under that key. In my testing I've found it to reliably retrive values in single-digit ms time.

There's also an api to save values under a key, optionally with cache expiry settings. Saving is much more time consuming than reading, but you probably won't (shouldn't) block on saving operations—although we'll look at a trick you should use to make sure you keep your worker alive until the save is complete.

Let's get started.

## Installation

You're agent will likely set up everything you need, but if you're curious, there's a wrangler command you'd run to create the KV namespace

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

Go ahead and hit Y, keep the default binding name, and your wrangler file should be updated

![Wrangler updated](/cloudflare_kv/img1.jpg)

Refresh your Cloudflare typings with

```bash
npx wrangler types
```

And just like that, your env object should now have a KV_AUTH value with the KV api. Let's take a look.

## Our use case

For my side projects I typically bypass the assigned, unique userId auth libraries like better-auth assign, and instead use the underlying OAuth provider's (ie Google) accountId. This isn't the best idea, since different providers could _theoretically_ have identical identifiers for different users, but for a side project that only uses Google auth, it's good enough, and it has the happy side effect of allowing you to change auth libraries easily, which I've experienced when moving from next-auth to Auth.js, and eventually to better-auth.

This means I'm constantly looking up the correct userId from my auth database. KV storage is a perfect, fast alternative to read those values.

### Reading values

When a user logs in, I need their userId, which I add to my web app's context. The session object better-auth creates has a user object with an id, but again, that's the assigned, unique userId; I want the underlying Google account id.

I can hopefully retrieve it from KV storage like so

```ts
let userId: string | null = await env.KV_AUTH.get(kvUserAccountKey(session.user.id));
```

or if that winds up null, I'll need to just query my database

```ts
if (!userId) {
  const [loggedInAccount] = db.select().from(account).where(eq(account.userId, session.user.id));

  userId = loggedInAccount.accountId;

  // TODO: save the id in KV storage for next time
}
```

### Saving in KV storage

Obviously we want to save the queried value into KV storage for next time, to avoid the database query. And for that, we use `env.KV_AUTH.put`.

This is a much slower operation than reading, so make sure you don't `await` it unless absolutely necessary. But you do want to ensure that your worker stays alive long enough for the save to finish, since you're not otherwise blocking the current request for that duration.

For that Cloudflare has the `waitUntil` helper. We'll import it

```ts
import { waitUntil } from "cloudflare:workers";
```

and then wrap the call to `put` in it:

```ts
if (!userId) {
  // ...

  waitUntil(env.KV_AUTH.put(kvUserAccountKey(session.user.id), loggedInAccount.accountId));
}
```

### Odds and ends

The `put` method can also take a third argument with expiration info, and metadata. Check out [the docs](https://developers.cloudflare.com/kv/api/write-key-value-pairs/) for more info.

And, unsurprisingly, our env.KV_AUTH object also has a `delete` method for removing items from our KV storage.

## Other use cases

The sky's the limit for what KV is useful for. Basically anything that you want looked up quickly, via a simple key. This use case was a bit of a stretch, but hopefully it was interesting than the canonical caching, or user configuration examples every other introduction would use.

## Wrapping up

KV storage in Cloudflare is a nice quality of life feature for Worker-based web apps (and Durable Objects). Having a way to reliably, and quickly look up state in an otherwise serverless environment can come in handy. Keep it in mind for the next time you have a use case that fits.

Happy Coding!
