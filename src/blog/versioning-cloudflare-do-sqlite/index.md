---
title: Versioning Durable Object's SQLite Storage
date: "2026-12-11T10:00:00.000Z"
description: Leveraging built-in key-value storage and Drizzle to effectively version SQLite schema
---

**Chris** - I don't love my title - tweak if you can do better

Cloudflare's Durable Object are an incredibly interesting, useful feature. I've written about it [a](https://blog.master.dev/durable-objects-on-cloudflare/) [few](https://blog.master.dev/making-the-most-of-vercels-ai-sdk-with-cloudflare-durable-objects/) times in the past. In short, they're a stable, persistent companion to Cloudflare's serverless workers feature. They have stable identies, and come with persistent SQLite storage, and even Web Socket support out of the box.

## Versioning SQLite

Instantiated Durable Objects have a consistent identity. Your application logic decides how exactly these identities are managed. For each Durable Object you code up, you can spin up a new instanciated identifier for each user of your application, or any other way you decide. Each DO instance has its own dedicated SQLite instance, can hibernate when not being actively used, and only spin back up when requested again.

Managing this the persistent storage against the on-demand nature of Durable Objects is what this post is about. SQLite out of the box is wonderful, but managing your schema requires a small amount of forethought and dilligence. Over any span of time you might push 2 or 3 schema updates to your SQLite storage. If you do that while some of your Durable Object _instances_ are hibernating, and for any web application at scale that will likely always be the case since it's unlikely all your DO instances are being used at any given time, then those Durable Objects instances will be multiple schema updates behind when they finally get woken up for their next request.

This will be a two-part post.

In part 1 we'll put together a versioning system for your database. We'll look at tracking which version your DB is on and updating that version, while applying missing schema updates _in a transactionally safe way_.

In part 2 we'll look at using Drizzle to automate and streamline the _creation of_ those DDL scripts.

## Running these demos yourself

The code in this post is from [this repo](https://github.com/arackaf/durable-object-kv-testing). Some demo's will be under different git tags, noted below. So just check out that tag as desired.

## Introducing (DO) KV storage

Durable Objects have access to their own key-value storage.

## Durable Object KV storage

## Wrapping up

Durable Objects are one of my favorite Cloudflare offerings. The built-in web socket, and SQLite support is wonderful. This post looked at their Key Value storage, which is like a cherry on top. It's backed by the same SQLite storage, is strongly consistent, and can even participate in transactions with that same SQLite storage. We looked at using it to help version SQLite schema, but there are endless other possibilities for it, whicgh hopefully this post inspires.

Happy coding!
