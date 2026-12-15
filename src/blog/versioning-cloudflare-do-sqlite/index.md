---
title: Versioning Durable Object's SQLite Storage
date: "2026-12-11T10:00:00.000Z"
description: Leveraging built-in key-value storage and Drizzle to effectively version SQLite schema
---

**Chris** - I don't love my title - tweak if you can do better

Cloudflare's Durable Object are an incredibly interesting, useful feature. I've written about it [a](https://blog.master.dev/durable-objects-on-cloudflare/) [few](https://blog.master.dev/making-the-most-of-vercels-ai-sdk-with-cloudflare-durable-objects/) times in the past. In short, they're a stable, persistent companion to Cloudflare's serverless workers feature. They have stable identies, and come with persistent SQLite storage, and even Web Socket support out of the box.

NOTE:

There is a legacy version of Durable Object storage that uses a different form of KV storage than that discussed in this post, without any SQLite. We're not discussing that here, and any new DOs you create will by default use the storage mechanisms discussed here.

## Versioning SQLite

Instantiated Durable Objects have a consistent identity. Your application logic decides how exactly these identities are managed. For each Durable Object you code up, you can spin up a new instanciated identifier for each user of your application, or any other way you decide. Each DO instance has its own persistent SQLite database, and its in-memory instance can be discarded when inactive and recreated when needed, without losing its persistent storage.

Managing this the persistent storage against the on-demand nature of Durable Objects is what this post is about. SQLite out of the box is wonderful, but managing your schema requires a small amount of forethought and dilligence. Over any span of time you might push 2 or 3 schema updates to your SQLite storage. If you do that while some of your Durable Object _instances_ are hibernating, and for any web application at scale that will likely always be the case since it's unlikely all your DO instances are being used at any given time, then those Durable Objects instances will be multiple schema updates behind when they finally get woken up for their next request.

This will be a two-part post.

In part 1 we'll put together a versioning system for your database. We'll look at tracking which version your DB is on and updating that version, while applying missing schema updates _in a transactionally safe way_.

In part 2 we'll look at using Drizzle to automate and streamline the _creation of_ those DDL scripts.

## Running these demos yourself

The code in this post is from [this repo](https://github.com/arackaf/durable-object-kv-testing). Some demo's will be under different git tags, noted below. So just check out that tag as desired.

## Introducing (DO) KV storage

Durable Objects have access to their own key-value storage. Please don't confuse this with the [Workers KV Storage](https://developers.cloudflare.com/kv/) which [I just wrote about](https://todo.com/my-last-post). Workers KV Storage is globally distributed, and eventually consistent. Durable Objects themselves have their own KV storage which is strongly consistent, and in fact backed by a DO's own SQLite storage.

In fact, Cloudflare provides an API for you to run KV updates, as well as SQLite commands _within a single SQLite transaction_. This is exactly what we need.

## DO SQLite and KV Overview

We can read, write and delete KV values within with `this.ctx.storage.kv.get(key)`, `this.ctx.storage.kv.put(key, value)` and `this.ctx.storage.kv.delete(key)`.

For SQLite, we can run queries via

```typescript
this.ctx.storage.sql.exec;
```

which returns you a structure with some helpers on it. Here's a method to read all tables within our SQLite database. This will be useful to see which schema migrations have run, and which have not.

```typescript
  getTables(): string[] {
    return this.ctx.storage.sql
      .exec<{ name: string }>("SELECT name FROM sqlite_master WHERE type = 'table' ORDER BY name")
      .toArray()
      .map((row) => row.name);
  }
```

### Transactions

Lastly, there's an api to run SQLite commands, and KV commands (which, again, are backed by SQLite) inside of a transaction

```ts
this.ctx.storage.transactionSync(() => {});
```

Any KV or SQLite commands you run within this callback will either all succeed together, or atomically rollback if an error happens at anytime.

I have a demo of this in the repo linked above, under the `kv-transactional-support` tag. Let's take a look.

## KV SQLite versioning demo

I had Claude cook up some DDL scripts to simulate changing schemas over time, along with a map of version number, to an import of that script

```typescript
const migrationLookup: Record<number, () => Promise<{ default: string }>> = {
  1: () => import("./migrations/version1.sql?raw"),
  2: () => import("./migrations/version2.sql?raw"),
  3: () => import("./migrations/version3.sql?raw"),
  4: () => import("./migrations/version4.sql?raw"),
  5: () => import("./migrations/version5.sql?raw"),
  6: () => import("./migrations/version6.sql?raw"),
  7: () => import("./migrations/version7.sql?raw"),
  8: () => import("./migrations/version8.sql?raw"),
  9: () => import("./migrations/version9.sql?raw"),
  10: () => import("./migrations/version10.sql?raw"),
};
```

version1.sql looks like this, and the same pattern follows for the rest

```sql
CREATE TABLE version1 (
  value VARCHAR(50)
);
```

And here's the Durable Object I had Claude put together

```typescript
export class TestDurableObject extends DurableObject<Env> {
  getTables(): string[] {
    return this.ctx.storage.sql
      .exec<{ name: string }>("SELECT name FROM sqlite_master WHERE type = 'table' ORDER BY name")
      .toArray()
      .map(row => row.name);
  }

  getVersion(): string | null {
    const version = this.ctx.storage.kv.get("version");
    return version === undefined ? null : JSON.stringify(version);
  }

  async setVersion(version: number, fail: FailMode = null): Promise<void> {
    const kv = this.ctx.storage.kv;
    const currentVersion = kv.get<number>("version") ?? 0;
    if (currentVersion >= version) {
      return;
    }

    // Load every migration's SQL first: transactionSync can't await.
    const migrations: string[] = [];
    for (let v = currentVersion + 1; v <= version; v++) {
      const { default: sql } = await migrationLookup[v]();
      migrations.push(sql);
    }

    this.ctx.storage.transactionSync(() => {
      for (const sql of migrations) {
        this.ctx.storage.sql.exec(sql);
        if (fail === "IN-SQL") {
          throw new Error("Simulated failure: IN-SQL (after first migration)");
        }
      }
      if (fail === "AFTER-SQL") {
        throw new Error("Simulated failure: AFTER-SQL (after all migrations)");
      }

      kv.put("version", version);
      if (fail === "AFTER-VERSION") {
        throw new Error("Simulated failure: AFTER-VERSION (after version was set)");
      }
    });
  }

  clear(): void {
    this.ctx.storage.transactionSync(() => {
      for (let v = 1; v <= 10; v++) {
        this.ctx.storage.sql.exec(`DROP TABLE IF EXISTS version${v}`);
      }
      this.ctx.storage.kv.delete("version");
    });
  }
}
```

## Running the Demo

I had Claude cook up this simple UI in order to see this in action

![Versioning Demo](/versioning-cloudflare-do-sqlite-pt1/img1.jpg)

We can call any Durable Object into existance. Read the version set, if any. And then ask it to upgrade to a given version. We can also specify if we want an error thrown at any time. The method we saw above takes all this, runs everything, and throws the error requested.

If we run a version upgrade, without any errors specified, we do indeed see the new tables for that version.

![Versioning Demo](/versioning-cloudflare-do-sqlite-pt1/img2.jpg)

And interestingly, after our first successful version update, we also see a new table `_cf_KV` which is where Cloudflare stores our KV data for that particular DO instance.

## Implementing Actual Versioning

Implementing actual, genuine versioning is just a variation on what we've already seen. Here's my entire Durable Object

```ts
import { DurableObject } from "cloudflare:workers";

const migrationLookup: Record<number, () => Promise<{ default: string }>> = {
  1: () => import("./migrations/version1.sql?raw"),
  2: () => import("./migrations/version2.sql?raw"),
  3: () => import("./migrations/version3.sql?raw"),
  4: () => import("./migrations/version4.sql?raw"),
  5: () => import("./migrations/version5.sql?raw"),
  6: () => import("./migrations/version6.sql?raw"),
  7: () => import("./migrations/version7.sql?raw"),
  8: () => import("./migrations/version8.sql?raw"),
  9: () => import("./migrations/version9.sql?raw"),
  10: () => import("./migrations/version10.sql?raw"),
};

const CURRENT_VERSION = 1;

export class TestDurableObject extends DurableObject<Env> {
  constructor(ctx: DurableObjectState, env: Env) {
    super(ctx, env);

    ctx.blockConcurrencyWhile(async () => {
      await this.setVersion(CURRENT_VERSION);
    });
  }
  getTables(): string[] {
    return this.ctx.storage.sql
      .exec<{ name: string }>("SELECT name FROM sqlite_master WHERE type = 'table' ORDER BY name")
      .toArray()
      .map(row => row.name);
  }

  getVersion(): string | null {
    const version = this.ctx.storage.kv.get("version");
    return version === undefined ? null : JSON.stringify(version);
  }

  async setVersion(version: number): Promise<void> {
    const kv = this.ctx.storage.kv;
    const currentVersion = kv.get<number>("version") ?? 0;
    if (currentVersion >= version) {
      return;
    }

    // Load every migration's SQL first: transactionSync can't await.
    const migrations: string[] = [];
    for (let v = currentVersion + 1; v <= version; v++) {
      const { default: sql } = await migrationLookup[v]();
      migrations.push(sql);
    }

    this.ctx.storage.transactionSync(() => {
      for (const sql of migrations) {
        this.ctx.storage.sql.exec(sql);
      }

      kv.put("version", version);
    });
  }
}
```

I moved my setVersion method's logic into the constructor, and I removed the forced exceptions. Then I set a top-level constant with the version number.

The one new piece is that my constructor logic wraps the version updating logic in

```ts
ctx.blockConcurrencyWhile(async () => {
```

That method blocks any code from running on this DO until that callback is finished (or until a 30 timeout is reached). This is exactly what we need to prevent anything from running until our SQLite schema is in the state we want.

### Our updated demo

The UI now takes a Durable Object ID, and provides one button to read the same things as before.

![Versioning Demo](/versioning-cloudflare-do-sqlite-pt1/img3.jpg)

When initially pulling up Durable Objects, the read button will immediately display the `_cf_KV` and `version1` tables.

### Bumping Versions

Here's the neat part. If we pull a few DOs up in our UI, click the Read button, and then change our VERSION constant to 2, re-deploy to Cloudflare, and then, on the same page we already have open, simply click the Read button again, we should hopefully immediately see a new `version2` table.

When a Durable Object adopts our updated, now deployed code, its in-memory instance is recreated. This causes our constructor to run again, blocking any requests from being handled until our schema-updating code here

```ts
ctx.blockConcurrencyWhile(async () => {
```

has finished. And it works! In the pic above, I ran this on all 3 Durable Objects seen. Then I bumped VERSION to 2 in the DO, re-deployed, and then clicked Read again in that top DO, and saw the new table.

NOTE: Updates to Durable Objects are eventually consistent. This makes sense: anything we deploy on Cloudflare is available anywhere in the world. For Durable Objects in particular, it's theoretically possible for active DOs to defer upgrading to newly deployed code for up to 5 minutes. This would simply mean that for a small amount of time some DOs would simply continue running old code, on the old schema, before upgrading, seeing our changes, and halting request handling so our `ctx.blockConcurrencyWhile` block can execute.

That updated code is on the `initial-versioning-poc-demo` tag.

## Wrapping up

Durable Objects are one of my favorite Cloudflare offerings. The built-in web socket, and SQLite support is wonderful. This post looked at their Key Value storage, which is like a cherry on top. It's backed by the same SQLite storage, is strongly consistent, and can even participate in transactions with that same SQLite storage. We looked at using it to help version SQLite schema, but there are endless other possibilities for it, whicgh hopefully this post inspires.

Happy coding!
