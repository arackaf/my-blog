---
title: Versioning, Durable Objects and SQLite
date: "2026-12-11T10:00:00.000Z"
description: Leveraging Durable Objects key-value storage to effectively version SQLite schema
---

Cloudflare is my favorite application deployment platform. I've written about it [a](https://blog.master.dev/introduction-to-cloudflare-workers-for-web-apps/) [few](https://blog.master.dev/cloudflare-workers-and-hyperdrive-with-tanstack-start/) [times](https://blog.master.dev/durable-objects-on-cloudflare/) in the past.

## Durable Object KV storage

## Wrapping up

Durable Objects are one of my favorite Cloudflare offerings. The built-in web socket, and SQLite support is wonderful. This post looked at their Key Value storage, which is like a cherry on top. It's backed by the same SQLite storage, is strongly consistent, and can even participate in transactions with that same SQLite storage. We looked at using it to help version SQLite schema, but there are endless other possibilities for it, whicgh hopefully this post inspires.

Happy coding!
