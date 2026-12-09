---
title: Key-value Storage in Cloudflare Workers
date: "2019-05-13T10:00:00.000Z"
description: An introduction to Cloudflare's key-value storage for workers
---

Cloudflare is a wonderful application deployment platform. I've written about it a few times in the past, [a](https://blog.master.dev/introduction-to-cloudflare-workers-for-web-apps/) [few](https://blog.master.dev/cloudflare-workers-and-hyperdrive-with-tanstack-start/) [times](https://blog.master.dev/durable-objects-on-cloudflare/) in the past.

This is a quick post about a really useful Cloudflare feature: Key Value storage.

## Why KV storage

Cloudflare Workers are serverless. They run on V8 isolates, spin up to serve a request, and then die out quickly. This is wonderful for effortless horizontal scaling, but you do

## Wrapping up

KV storage in Cloudflare is a nice quality of life feature for Worker-based web apps (and Durable Objects). Having a way to reliably, and quickly look up some state in an otherwise serverless environment can come in handy. Keep it in mind for the next time you have a use case that fits.

Happy Coding!
