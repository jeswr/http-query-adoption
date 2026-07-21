# HTTP QUERY (RFC 10008) — ecosystem adoption tracker

Tracking adoption of the [HTTP QUERY method](https://www.rfc-editor.org/rfc/rfc10008.html) (RFC 10008 — Proposed Standard; IANA-registered, safe + idempotent) across the web ecosystem.

QUERY is a safe, idempotent, cacheable method carrying a request body whose content defines the query — the missing middle between GET (no body, URL-length-bound) and POST-as-read (unsafe, uncacheable).

## Specs & standards positions
- WHATWG Fetch — integration (method normalization, CORS, caching): [whatwg/fetch#1938](https://github.com/whatwg/fetch/issues/1938)
- WHATWG HTML — declarative `<form method="query">`: [whatwg/html#12594](https://github.com/whatwg/html/issues/12594)
- Mozilla standards position: [mozilla/standards-positions#1430](https://github.com/mozilla/standards-positions/issues/1430)
- WebKit standards position: [WebKit/standards-positions#692](https://github.com/WebKit/standards-positions/issues/692)
- IETF — RFC 10008; WG tracking label [`query-method`](https://github.com/httpwg/http-extensions/labels/query-method)

## Clients
- Node.js **undici** (the `fetch` implementation for Node): [#5459](https://github.com/nodejs/undici/pull/5459) (support) · [#5454](https://github.com/nodejs/undici/issues/5454) (request)
- Rust `http` crate — `Method::QUERY` constant (merged, [hyperium/http#798](https://github.com/hyperium/http/pull/798)): [hyperium/http#847](https://github.com/hyperium/http/issues/847); inherited by **reqwest** ([seanmonstar/reqwest#3056](https://github.com/seanmonstar/reqwest/issues/3056))
- Go **resty**: [go-resty/resty#1187](https://github.com/go-resty/resty/pull/1187) (support)
- Go **req** (imroc/req): [imroc/req#508](https://github.com/imroc/req/pull/508) (support)
- Go standard library `net/http` — `MethodQuery` constant [golang/go#80058](https://github.com/golang/go/issues/80058); RFC 10008 §2.5 QUERY redirect handling [golang/go#80488](https://github.com/golang/go/issues/80488) · [CL 803520](https://go-review.googlesource.com/c/go/+/803520)

## Servers
- Eclipse Jetty: [jetty/jetty.project#15316](https://github.com/jetty/jetty.project/pull/15316)
- Apache Tomcat: [apache/tomcat#1026](https://github.com/apache/tomcat/pull/1026)

## Libraries / SDKs
- Go — **query-go-sdk** (dependency-free client + server; Accept-Query as RFC 9651 Structured Fields, Content-Location/Location semantics, §2.5 redirects, cache keys): [thatwasyahya/query-go-sdk](https://github.com/thatwasyahya/query-go-sdk)
- Rust — **http-query** (client + server; reqwest + axum): [thatwasyahya/http-query](https://github.com/thatwasyahya/http-query)

## Caches / CDNs
- Cloudflare workerd — body-keyed QUERY caching (RFC 10008 §2.7): [cloudflare/workerd#6849](https://github.com/cloudflare/workerd/issues/6849)

## Frameworks
- Spring: [spring-projects/spring-framework#36988](https://github.com/spring-projects/spring-framework/issues/36988)
- Ruby on Rails (forum proposal): [discuss.rubyonrails.org #91255](https://discuss.rubyonrails.org/t/proposal-support-for-the-http-query-method-rfc-10008/91255)

## Adopters
- W3C Linked Web Storage protocol — QUERY for search / type-index: [w3c/lws-protocol#179](https://github.com/w3c/lws-protocol/pull/179)

## Related: digest-based QUERY cache negotiation (proposal)
A sketch for letting a digest-aware cache answer a QUERY without re-uploading the body (RFC 9530 `Content-Digest` + `Expect: 100-continue`). Discussion is on the IETF HTTP WG mailing list (`ietf-http-wg@w3.org`); the initial GitHub issue [httpwg/http-extensions#3469](https://github.com/httpwg/http-extensions/issues/3469) redirected there.

---
Maintained by [@jeswr](https://github.com/jeswr). Status reflects the last update.
