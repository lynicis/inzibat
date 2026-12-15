# Inzibat launch copy

Before sharing, publish the [README](../README.md#quickstart) and upload [the banner](inzibat.png) under GitHub **Settings → General → Social preview**. The README image doesn't update link previews.

## Short social post

```text
How do you test “out of stock” when someone keeps restocking staging?

With Inzibat, record the sold-out response once and replay it as a static HTTP mock in CI. Keep other routes live through the proxy. One Go binary.

https://github.com/Lynicis/inzibat#quickstart
```

**Image alt text:** Inzibat's helmeted Go gopher beside the words “Mock HTTP APIs. Proxy live routes. One Go binary.”

## Show HN

[Hacker News asks authors to write their own posts](https://news.ycombinator.com/newsguidelines.html). Use this draft for reference, not verbatim.

**Working title:** Show HN: Inzibat – An HTTP mock server and recording proxy in one Go binary

**URL:** https://github.com/Lynicis/inzibat

**Opening comment outline:**

- Start with the real API dependency that prompted you to build Inzibat. What made it hard to test?
- Walk through the [quickstart](https://github.com/Lynicis/inzibat#quickstart): proxy `GET /stock/42`, capture a sold-out response with `--record`, then export it with `inzibat record export --format inzibat -o mocks.json`. Stop the proxy and run `inzibat start -c mocks.json`. The test still gets the sold-out response when the inventory service is offline.
- Explain the tradeoff: the export keeps one static response per method and path. If the same item sells out and gets restocked during recording, only the last response survives.
- Ask how others handle tests that need several different responses from the same endpoint.
