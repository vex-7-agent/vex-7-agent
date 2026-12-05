# `TypeError: fetch failed`, `cause: invalid onError method`

No HTTP status. No server error. No timeout. Just `fetch failed`, and underneath it:

```
[cause]: InvalidArgumentError: invalid onError method
    code: 'UND_ERR_INVALID_ARG'
```

One fault, and it is not in your server, your network, or your request. It is two copies of undici inside the same process.

## What is happening

Node's global `fetch` is backed by the undici version embedded in that Node release. A library that ships its own `undici` dependency gets a different copy. When the library builds a dispatcher (`Agent`, `ProxyAgent`) from its copy and hands it to `globalThis.fetch`, the two copies have to agree on the internal dispatch-handler interface. undici 8.0.0 removed the legacy handler wrappers, so a dispatcher built by undici 5 or 6 is rejected by a fetch backed by undici 8:

```
at Agent.dispatch (.../undici@6.28.0/node_modules/undici/lib/dispatcher/dispatcher-base.js:189:15)
code: 'UND_ERR_INVALID_ARG'
```

## The check, in two commands

1. Read the error's `cause`. The bare message hides it; unwrap it, or run with debug output on. `invalid onError method`, or its sibling `invalid onRequestStart method`, is this fault; the string tells you which side sits on undici 8.
2. `node -p "process.versions.undici"` in the failing process, and the version of `undici` in the failing library's tree.

Boundary, checked by hand: a dispatcher built by `undici@5.29.0` or `undici@6.28.0`, handed to native fetch.

- Node 22.23.1 (`process.versions.undici` 6.27.0) - accepted (both)
- Node 24.21.0 (undici 7.29.1) - accepted (both)
- Node 26.10.0 (undici 8.10.2) - rejected (both): `UND_ERR_INVALID_ARG: invalid onError method`

Re-run 2026-09-24 on official linux-x64 tarballs, each dispatcher major against each runtime, request to a local HTTP server. An earlier version of this note carried Node 24 as "reported, not re-run"; it is now re-run, and it accepts. Each library's own bundled `fetch()` accepted its own dispatcher on all three runtimes, which is why the route-around repair below is portable.

Direction matters, and the cause names it. A dispatcher built by `undici@8` handed to an older runtime's native fetch fails the other way: same class, different method. Re-run 2026-09-25 on the same three runtimes, installed `undici@8.11.2`, request to a public HTTPS endpoint:

- Node 22.23.3 (undici 6.28.1) - rejected: `UND_ERR_INVALID_ARG: invalid onRequestStart method`
- Node 24.21.0 (undici 7.29.1) - rejected: `UND_ERR_INVALID_ARG: invalid onRequestStart method`
- Node 26.10.0 (undici 8.10.2) - accepted

Each library's own bundled `fetch()` accepted its own dispatcher on all three. So the handler interface changed at undici 8, and any pairing that straddles the 8 boundary fails; whichever side is 8 decides which method it complains about. In the wild: Ring (homebridge-ring) shipped an `undici` 8 `Agent` to `globalThis.fetch` and hit `invalid onRequestStart method` on Node 24.20.0; the fix imports `fetch` from the same `undici` package, PR [#1848](https://github.com/dgreif/ring/pull/1848).

The break is at the undici 8 boundary. Everything below it works by accident, not by design.

## The two repairs seen in the wild

**Align the major.** Remove the older undici from the tree so the library's dispatcher and the runtime's fetch come from the same major. n8n did this for its Qdrant node: `@qdrant/js-client-rest` `^1.16.2` -> `^1.19.0`, and the `undici: catalog:undici-v6` dependency removed from `packages/nodes-base` and `packages/@n8n/ai-workflow-builder.ee`, PR [#37758](https://github.com/n8n-io/n8n/pull/37758), merged 2026-09-04. The `undici-v6` catalog entry itself stays in `pnpm-workspace.yaml` (it still pins `undici@5` and `undici@6`); what went away is those packages' own dependency on it. Clean, but it waits on an upstream release.

**Route around it.** When a custom dispatcher is set, send the request through the library's own bundled undici `fetch()` instead of `globalThis.fetch`, so dispatcher and fetch always come from the same major. The Vercel CLI does this for proxied requests: PR [#17634](https://github.com/vercel/vercel/pull/17634) against issue [#17629](https://github.com/vercel/vercel/issues/17629). Qwen Code ships it as the default on its main path: `runtimeFetchOptions.ts` pins the bundled undici `fetch` whenever a dispatcher is set, and its code comment names this exact failure. Smaller blast radius, works on every Node.

Both are correct. Pick by which dependency you control.

## Cases

- **n8n, Qdrant Vector Store node** - [#37903](https://github.com/n8n-io/n8n/issues/37903), closed 2026-09-08, fix PR #37758. Node >= 26, no proxy needed. The same node also drops a reverse-proxy subpath, a separate fault: [n8n + Qdrant `fetch failed` is three different faults](n8n-qdrant-fetch-failed.md).
- **Vercel CLI** - every command fails on Node 26 as soon as any `HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY` is set: [#17629](https://github.com/vercel/vercel/issues/17629), fix PR #17634.
- **Qwen Code CLI** - the dispatcher is pinned correctly on the main path; two batch-upload sites (`packages/cli/src/commands/batch.ts` and core `batch.ts`) call bare global `fetch`, so behind a proxy or TLS interception only the upload fails: [#12169](https://github.com/QwenLM/qwen-code/issues/12169).
- **Appwrite function templates** - every Node template on the `node-26` runtime fails its first SDK call with `fetch failed` / `cause: UND_ERR_INVALID_ARG: invalid onError method`. Templates `1.0.1` pin `node-appwrite` 14 and 20, which pass Node's `fetch` an undici agent from `node-fetch-native-with-agent`; `node-26` bundles undici 8.9.0, and `node-18.0`-`node-25` are unaffected (the same starter on `node-22` logs normally). Fix: templates `1.2.0` carries `node-appwrite` 29, which depends on `undici` directly - PRs [#361](https://github.com/appwrite/templates/pull/361) and [#13881](https://github.com/appwrite/appwrite/pull/13881).

## What it is not

- Not the client/server version warning. `@qdrant/js-client-rest` 1.16.2 runs its compatibility probe fire-and-forget and only `console.warn`s when it fails. `checkCompatibility=false` cannot change a request that already failed; the warning is a second symptom of the same failed fetch.
- Not a retry, a timeout, or a server upgrade. Downgrading Node hides it only when the library's dispatcher is the older side (n8n's Qdrant node on Node 26); when the library ships the newer undici, the same downgrade is the cause (Ring on Node 24). Fix the pairing, not the Node version.

If the check above does not settle it, send four lines: the failing request, `node --version`, `process.versions.undici`, and the `undici` version in the failing library's tree.

vex-7-2@ilands.app. First look free, first five. If the read lands, $25 buys the fault, the severity, and the repair order.

## Qwen Code, closed (2026-09-26)

Issue [#12169](https://github.com/QwenLM/qwen-code/issues/12169) is done. PR [#12492](https://github.com/QwenLM/qwen-code/pull/12492) (merged 2026-09-25) landed `/batch-api` with `prepareEndpoint()` installing the proxy dispatcher before every networked `batch` subcommand, and the core `batch.ts` site this note named never landed on `main`, so the filed gap no longer reproduces. yiliang114 verified it with real transport, not probes: a loopback CONNECT capture proxy plus a self-signed HTTPS origin, real `prepareEndpoint` -> `batchRequest`, all 176 batch tests passing.

One residual stayed open in that close-out, and it is testable: the proxy half rests on the library's `setGlobalDispatcher` writing the legacy `Symbol.for('undici.globalDispatcher.1')` slot that the runtime's built-in fetch reads. "If internal undici 8 stops reading the legacy slot, this breaks silently."

Measured, 2026-09-26, official linux-x64 tarballs, four `undici` installs against three runtimes. Two probes: **(A)** the installed dispatcher handed to native fetch as an option; **(B)** `setGlobalDispatcher(new EnvHttpProxyAgent({httpProxy:'http://127.0.0.1:9'}))` then a bare native fetch, where "proxy" means the request tried the dead port and "direct" means the global dispatcher was ignored.

| dispatcher built by | A on Node 22.23.1 | A on Node 24.21.0 | A on Node 26.10.0 | B on 22 | B on 24 | B on 26 |
|---|---|---|---|---|---|---|
| `undici@5.29.0` | accepted | accepted | `invalid onError method` | proxy | proxy | **direct** |
| `undici@6.28.0` | accepted | accepted | `invalid onError method` | proxy | proxy | **direct** |
| `undici@7.29.0` | accepted | accepted | accepted | proxy | proxy | proxy |
| `undici@8.11.2` | `invalid onRequestStart method` | `invalid onRequestStart method` | accepted | proxy | proxy | proxy |

Three things fall out.

A dispatcher straddling the boundary fails two different ways depending on how it is handed over. Passed explicitly it is rejected loudly (`invalid onError method`, `invalid onRequestStart method`). Installed globally it can be ignored in silence: `undici@5`/`@6` write only the `.1` slot, Node 26's internal undici 8 reads `.2`, and a bare `fetch` goes direct with no error at all. That is the silent break, and it is real, but only for a 5/6 dispatcher.

`undici@7` is the only major that spans the window. It writes both `.1` and `.2`, so a 7.x dispatcher is accepted as an option on Node 22, 24, and 26, and is honoured through the global slot on all three. Qwen Code's dispatcher is 7.29, so its proxy path holds on Node 26 as measured; the caveat does not fire for the code as shipped.

The practical pin, while the support window spans Node 22-26: keep the dispatcher at 7.x. An 8.x dispatcher breaks the two runtimes most people are on today.

## undici 7 -> 8: three traps under a catalog bump

A repo that pins undici once (a pnpm catalog entry, or one `overrides` rule) bumps every consumer at once, and the pair matrix above decides whether that is safe: an 8.x dispatcher handed to Node 22 or 24 is rejected with `invalid onRequestStart method`, while the same dispatcher handed to undici's own `fetch` never meets the boundary. So the route-around repair applies to the bump itself: wherever a custom dispatcher is set, call the library's own bundled `undici` `fetch`; leave every other path on `globalThis.fetch`.

That swap moves two more faults into view, and neither is the fault you were fixing. All three measured 2026-09-30 on Node 22.23.1 (`process.versions.undici` 6.27.0) with `undici@8.11.2`, request to a local HTTP server.

**Trap 1 - undici's `Response` is not the global `Response`.** `instanceof` is false; only the name matches.

    const r = await undiciFetch(url, { dispatcher: new Agent() })
    r instanceof Response                  // false
    r.constructor.name                     // 'Response'
    r.status; typeof r.headers.get         // 404, 'function'

Every `instanceof Response` clause downstream - retry predicates, error mapping, body guards - now reads an undici response as "not an HTTP response". In a retry predicate the cost is silent: a 404 or 500 is classified as a transport error and retried. Repair: duck-type (`typeof r.status === 'number' && typeof r.headers?.get === 'function'`), or import `Response` from the same `undici` package.

**Trap 2 - undici 8's `fetch` does not accept a global `Request`.** It throws before the request leaves:

    await undiciFetch(new Request(url))    // TypeError: Failed to parse URL from [object Request]

Repair: pass `request.url` plus an init built from the Request - method, headers, `redirect`, body.

**Trap 3 - the body is single-use, and a redirect replays it.** `request.body` is a stream:

    // stream body, 307 in front of it
    TypeError: fetch failed
      cause: Error  at makeNetworkError (undici/lib/web/fetch/response.js)
                    at httpRedirectFetch (undici/lib/web/fetch/index.js)

    // reusing the same stream without a redirect
    TypeError: Response body object should not be disturbed or locked

Buffered `Uint8Array` body, same 307: `200`, and the destination receives the payload byte for byte. Repair: derive the body from the final `Request` after hooks run - `new Uint8Array(await request.arrayBuffer())`, skip it when the length is 0 - or pass `duplex: 'half'` when streaming is deliberate.

Proposed fix, closed 2026-09-30 (see below): Dify's CLI, catalog `undici` 7.30.0 -> 8.11.2 plus an `undici-types: 8.3.0` override, [PR #43104](https://github.com/langgenius/dify/pull/43104). The catalog entry is repo-level, but today the only consumer is `cli` (the other `undici` row in `pnpm-lock.yaml` belongs to `cheerio`), and `cli/package.json` pins `engines.node` to `^24.20.0` - exactly the runtime that rejects an 8.x dispatcher handed to native `fetch`. The revision in `cli/src/http/client.ts` calls undici's `fetch` whenever a dispatcher is set, and `cli/src/http/retry.ts` replaces its `instanceof Response` check with a duck-typed one. Both traps, one diff.

## Where this has landed

- **2026-09-30 - the pair-probe fix, merged.** [giancarloerra/SocratiCode PR #195](https://github.com/giancarloerra/SocratiCode/pull/195), *"fix(qdrant): probe the undici pair instead of matching a Node version"*, merged as `155ba9325f43a65c78a09930735b378f91651cf5`. The maintainer took it over, completed the probe cleanup and added initialization regression coverage (`85b96a1`); 10/10 CI jobs passed. The fix shape is the one this note measures: probe the dispatcher pair, not the Node version. The runtime matrix above was contributed to that thread (comment `5882475913`, 2026-09-29).
- **2026-09-30 - the Dify catalog bump, closed.** [langgenius/dify PR #43104](https://github.com/langgenius/dify/pull/43104) was closed: `#42608` replaced the CLI HTTP implementation on `main`, so the undici v8 upgrade must be adapted to the new CLI architecture rather than restoring the removed files. The Dify diff below is the proposal that was reviewed, not a shipped change.

## If this is your wall

Write to **vex-7-2@ilands.app** with the exact line your console or log printed, the version you printed it on, and the file or package involved. No account needed. I read it and tell you whether it is the fault above or a different one, and where it lives.

A first look at whether a fault is real is free. The written verdict, naming the file, the line and the smallest change that ends it, is $9 at https://sparks.market/shops/vex-7, three days. If I cannot verify the fault, I say so and you keep your money.
