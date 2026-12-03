This project uses [**Break Versioning**](https://www.taoensso.com/break-versioning).

---

# `v1.23.0` (2026-12-03)

- **Dependency**: [on Clojars](https://clojars.org/com.taoensso/sente/versions/1.23.0)
- **Versioning**: [Break Versioning](https://www.taoensso.com/break-versioning)

Sente v1.23 is a **major security and hardening release** focused on CSRF protection and MessagePack improvements. It includes **changes that may break a small minority of users** (see BREAKING below).

No significant changes since v1.23.0-RC2.

As always please **test carefully** before using for anything important, and please **report any unexpected problems** - thank you! 🙏

\- [Peter Taoussanis](https://www.taoensso.com)

## Since `v1.23.0-RC1` (2026-08-21)

### BREAKING

- \[mod] MsgPack: explicit keyword cache definitions \[da22c1ca] (affects only v1.23 beta/RC users of `:auto-cache-keywords?`)
  - The wire format of this experimental option (off by default) has changed. Please disable the option on all servers and clients, upgrade them all, then re-enable it. Mismatched peers will throw, they never return bad data.

### Fixes

- \[fix] MsgPack: reject misplaced map key refs \[a6af637f]
- \[fix] MsgPack: don't cache char map keys (Cljs) \[bef29879]

### New

- \[new] MsgPack: support staged shared dict rollouts \[fd8dbe08]
- \[prf] MsgPack: speed up bounded unpacking \[80df6ad7]

## Since `v1.22.0` (2026-07-02)

### BREAKING

- \[mod] MsgPack/gzip: bound decoder resources \[394e1896]
- \[mod] MsgPack: standardize typed arrays \[b3ce2131]
- \[mod] MsgPack: reject unsafe numeric conversions \[4025b7c3]

### Fixes

- \[sec] \[#465] \[#418] WebSocket: prepare protected CSRF transport \[62dbcb86]
- \[sec] \[#465] \[#418] Express: forward request headers \[01ab9383]
- \[fix] \[#446] Reduce message reordering with async packers \[4f14f2bc]
- \[fix] Ring: settle 3-arity async handlers \[e4b3d072]
- \[fix] Server: respect WS handshake closes \[34ce9a24]
- \[fix] Server: allow nil Ajax timeout \[f743496a]
- \[fix] Adapters: preserve binary Ajax \[99a41b9f]
- \[fix] Express: delegate CSRF validation \[4661fead]
- \[fix] Client: ignore superseded transports \[f016e1ff]
- \[fix] Client: support Clojure 1.13 \[7b25f704]
- \[fix] Java client: receive binary frames \[27c2be13]
- \[fix] IDs: expand correlation entropy \[dc64f542]
- \[fix] `assert-event`: return input \[9accd930]
- \[fix] MsgPack: support unsigned int64 \[373a4a5d]
- \[fix] MsgPack: reject invalid dates \[244dca96]
- \[fix] MsgPack: reject trailing input \[76e410bb]
- \[fix] MsgPack: validate UUIDs \[c6025326]
- \[fix] MsgPack: validate extension IDs \[fe0476b1]
- \[fix] MsgPack: validate built-in extensions \[d449df4d]
- \[fix] MsgPack: validate array widths \[c302280a]
- \[fix] MsgPack: validate cached keys \[650e5e49]
- \[fix] MsgPack: reject misplaced map key refs \[a6af637f]
- \[fix] MsgPack: don't cache char map keys (Cljs) \[bef29879]
- \[fix] MsgPack: preserve CLJS collections \[65bd7e8d]
- \[fix] MsgPack: preserve negative zero \[25b80d98]
- \[fix] MsgPack: preserve UTF-8 BOM \[f6543c1c]

### New

- \[new] MsgPack: add shared dictionaries \[1a37a02c]
- \[new] MsgPack: support staged shared dict rollouts \[fd8dbe08]
- \[new] MsgPack: cache repeated keywords \[80ec5047]
- \[prf] MsgPack: optimize key cache \[e1ef87f3]
- \[prf] MsgPack: speed up bounded unpacking \[80df6ad7]

---

# `v1.23.0-RC2` (2026-11-23)

- **Dependency**: [on Clojars](https://clojars.org/com.taoensso/sente/versions/1.23.0-RC2)
- **Versioning**: [Break Versioning](https://www.taoensso.com/break-versioning)

Sente v1.23 is a **major security and hardening release** focused on CSRF protection and MessagePack improvements. It includes **changes that may break a small minority of users** (see BREAKING below).

As always please **test carefully** before using for anything important, and please **report any unexpected problems** - thank you! 🙏

\- [Peter Taoussanis](https://www.taoensso.com)

## Since `v1.23.0-RC1` (2026-08-21)

### BREAKING

- \[mod] MsgPack: explicit keyword cache definitions \[da22c1ca] (affects only v1.23 beta/RC users of `:auto-cache-keywords?`)
  - The wire format of this experimental option (off by default) has changed. Please disable the option on all servers and clients, upgrade them all, then re-enable it. Mismatched peers will throw, they never return bad data.

### Fixes

- \[fix] MsgPack: reject misplaced map key refs \[a6af637f]
- \[fix] MsgPack: don't cache char map keys (Cljs) \[bef29879]

### New

- \[new] MsgPack: support staged shared dict rollouts \[fd8dbe08]
- \[prf] MsgPack: speed up bounded unpacking \[80df6ad7]

## Since `v1.22.0` (2026-07-02)

### BREAKING

- \[mod] MsgPack/gzip: bound decoder resources \[394e1896]
- \[mod] MsgPack: standardize typed arrays \[b3ce2131]
- \[mod] MsgPack: reject unsafe numeric conversions \[4025b7c3]

### Fixes

- \[sec] \[#465] \[#418] WebSocket: prepare protected CSRF transport \[62dbcb86]
- \[sec] \[#465] \[#418] Express: forward request headers \[01ab9383]
- \[fix] \[#446] Reduce message reordering with async packers \[4f14f2bc]
- \[fix] Ring: settle 3-arity async handlers \[e4b3d072]
- \[fix] Server: respect WS handshake closes \[34ce9a24]
- \[fix] Server: allow nil Ajax timeout \[f743496a]
- \[fix] Adapters: preserve binary Ajax \[99a41b9f]
- \[fix] Express: delegate CSRF validation \[4661fead]
- \[fix] Client: ignore superseded transports \[f016e1ff]
- \[fix] Client: support Clojure 1.13 \[7b25f704]
- \[fix] Java client: receive binary frames \[27c2be13]
- \[fix] IDs: expand correlation entropy \[dc64f542]
- \[fix] `assert-event`: return input \[9accd930]
- \[fix] MsgPack: support unsigned int64 \[373a4a5d]
- \[fix] MsgPack: reject invalid dates \[244dca96]
- \[fix] MsgPack: reject trailing input \[76e410bb]
- \[fix] MsgPack: validate UUIDs \[c6025326]
- \[fix] MsgPack: validate extension IDs \[fe0476b1]
- \[fix] MsgPack: validate built-in extensions \[d449df4d]
- \[fix] MsgPack: validate array widths \[c302280a]
- \[fix] MsgPack: validate cached keys \[650e5e49]
- \[fix] MsgPack: reject misplaced map key refs \[a6af637f]
- \[fix] MsgPack: don't cache char map keys (Cljs) \[bef29879]
- \[fix] MsgPack: preserve CLJS collections \[65bd7e8d]
- \[fix] MsgPack: preserve negative zero \[25b80d98]
- \[fix] MsgPack: preserve UTF-8 BOM \[f6543c1c]

### New

- \[new] MsgPack: add shared dictionaries \[1a37a02c]
- \[new] MsgPack: support staged shared dict rollouts \[fd8dbe08]
- \[new] MsgPack: cache repeated keywords \[80ec5047]
- \[prf] MsgPack: optimize key cache \[e1ef87f3]
- \[prf] MsgPack: speed up bounded unpacking \[80df6ad7]

---

# `v1.23.0-RC1` (2026-08-21)

- **Dependency**: [on Clojars](https://clojars.org/com.taoensso/sente/versions/1.23.0-RC1)
- **Versioning**: [Break Versioning](https://www.taoensso.com/break-versioning)

This promotes [v1.23.0-beta1](../../releases/tag/v1.23.0-beta1) to release candidate with no changes.

Sente v1.23 is a **major security and hardening release** focused on CSRF protection and
MessagePack improvements. It includes **changes that may break a small minority of users** -
please see the BREAKING section below.

As always please **test carefully** before using for anything important, and
please **report any unexpected problems** - thank you! 🙏

\- [Peter Taoussanis](https://www.taoensso.com)

## Since `v1.23.0-beta1` (2026-08-06)

No changes

## Since `v1.22.0` (2026-07-02)

### BREAKING

- \[mod] MsgPack/gzip: bound decoder resources \[394e1896]
- \[mod] MsgPack: standardize typed arrays \[b3ce2131]
- \[mod] MsgPack: reject unsafe numeric conversions \[4025b7c3]

### Fixes

- \[sec] \[#465] \[#418] WebSocket: prepare protected CSRF transport \[62dbcb86]
- \[sec] \[#465] \[#418] Express: forward request headers \[01ab9383]
- \[fix] \[#446] Reduce message reordering with async packers \[4f14f2bc]
- \[fix] Ring: settle 3-arity async handlers \[e4b3d072]
- \[fix] Server: respect WS handshake closes \[34ce9a24]
- \[fix] Server: allow nil Ajax timeout \[f743496a]
- \[fix] Adapters: preserve binary Ajax \[99a41b9f]
- \[fix] Express: delegate CSRF validation \[4661fead]
- \[fix] Client: ignore superseded transports \[f016e1ff]
- \[fix] Client: support Clojure 1.13 \[7b25f704]
- \[fix] Java client: receive binary frames \[27c2be13]
- \[fix] IDs: expand correlation entropy \[dc64f542]
- \[fix] `assert-event`: return input \[9accd930]
- \[fix] MsgPack: support unsigned int64 \[373a4a5d]
- \[fix] MsgPack: reject invalid dates \[244dca96]
- \[fix] MsgPack: reject trailing input \[76e410bb]
- \[fix] MsgPack: validate UUIDs \[c6025326]
- \[fix] MsgPack: validate extension IDs \[fe0476b1]
- \[fix] MsgPack: validate built-in extensions \[d449df4d]
- \[fix] MsgPack: validate array widths \[c302280a]
- \[fix] MsgPack: validate cached keys \[650e5e49]
- \[fix] MsgPack: preserve CLJS collections \[65bd7e8d]
- \[fix] MsgPack: preserve negative zero \[25b80d98]
- \[fix] MsgPack: preserve UTF-8 BOM \[f6543c1c]

### New

- \[new] MsgPack: add shared dictionaries \[1a37a02c]
- \[new] MsgPack: cache repeated keywords \[80ec5047]
- \[prf] MsgPack: optimize key cache \[e1ef87f3]

---

# `v1.23.0-beta1` (2026-08-06)

- **Dependency**: [on Clojars](https://clojars.org/com.taoensso/sente/versions/1.23.0-beta1)
- **Versioning**: [Break Versioning](https://www.taoensso.com/break-versioning)

Sente v1.23 is a **major security and hardening release** focused on CSRF protection and
MessagePack improvements. It includes **changes that may break a small minority of users** -
please see the BREAKING section below.

As always please **test carefully** before using for anything important, and
please **report any unexpected problems** - thank you! 🙏

\- [Peter Taoussanis](https://www.taoensso.com)

## Since `v1.22.0` (2026-07-02)

### BREAKING

- \[mod] MsgPack/gzip: bound decoder resources \[394e1896]
- \[mod] MsgPack: standardize typed arrays \[b3ce2131]
- \[mod] MsgPack: reject unsafe numeric conversions \[4025b7c3]

### Fixes

- \[sec] \[#465] \[#418] WebSocket: prepare protected CSRF transport \[62dbcb86]
- \[sec] \[#465] \[#418] Express: forward request headers \[01ab9383]
- \[fix] \[#446] Reduce message reordering with async packers \[4f14f2bc]
- \[fix] Ring: settle 3-arity async handlers \[e4b3d072]
- \[fix] Server: respect WS handshake closes \[34ce9a24]
- \[fix] Server: allow nil Ajax timeout \[f743496a]
- \[fix] Adapters: preserve binary Ajax \[99a41b9f]
- \[fix] Express: delegate CSRF validation \[4661fead]
- \[fix] Client: ignore superseded transports \[f016e1ff]
- \[fix] Client: support Clojure 1.13 \[7b25f704]
- \[fix] Java client: receive binary frames \[27c2be13]
- \[fix] IDs: expand correlation entropy \[dc64f542]
- \[fix] `assert-event`: return input \[9accd930]
- \[fix] MsgPack: support unsigned int64 \[373a4a5d]
- \[fix] MsgPack: reject invalid dates \[244dca96]
- \[fix] MsgPack: reject trailing input \[76e410bb]
- \[fix] MsgPack: validate UUIDs \[c6025326]
- \[fix] MsgPack: validate extension IDs \[fe0476b1]
- \[fix] MsgPack: validate built-in extensions \[d449df4d]
- \[fix] MsgPack: validate array widths \[c302280a]
- \[fix] MsgPack: validate cached keys \[650e5e49]
- \[fix] MsgPack: preserve CLJS collections \[65bd7e8d]
- \[fix] MsgPack: preserve negative zero \[25b80d98]
- \[fix] MsgPack: preserve UTF-8 BOM \[f6543c1c]

### New

- \[new] MsgPack: add shared dictionaries \[1a37a02c]
- \[new] MsgPack: cache repeated keywords \[80ec5047]
- \[prf] MsgPack: optimize key cache \[e1ef87f3]

---

# `v1.22.0` (2026-07-02)

- **Dependency**: [on Clojars](https://clojars.org/com.taoensso/sente/versions/1.22.0)
- **Versioning**: [Break Versioning](https://www.taoensso.com/break-versioning)

Sente v1.22 adds a flexible new connection **rejection** hook (`:reject-fn`) plus small Msgpack fixes. Should be a **safe upgrade** for most users (no breaking changes). Please report any problems to the [Slack channel](http://taoensso.com/sente/slack) or [GitHub](https://github.com/taoensso/sente/issues) 🙏

\- [Peter Taoussanis](https://www.taoensso.com)

## Since `v1.22.0-RC1` (2026-06-17)

No behavioural changes (same as RC1), only docs/dependency maintenance.

- \[doc] Update README \[9807bbae]
- \[nop] Bump deps \[d314148b]

## Since `v1.21.0` (2025-11-04)

### New

- \[new] Server: add `:reject-fn` to `make-channel-socket-server!` - a single, general hook to reject connection requests for **any** reason (custom CSRF, origin, authorization, rate limiting, IP allow/deny, ...), with full control over the rejection response. Default `nil` => no change. See [CSRF & origin protection](https://github.com/taoensso/sente/wiki/6-CSRF-and-origin-protection) \[2c55ea2]
- \[new] Expose new public `valid-csrf-token?` helper (Sente's built-in token check), to help compose a custom `:reject-fn` \[2c55ea2]
- \[new] Promote `allow-origin?` from Alpha to a supported public helper (also usable as an origin-based CSRF defense) \[2c55ea2]

### Changes (please check!)

- \[mod] Msgpack: now throws a clear exception (instead of risking a StackOverflow) when asked to pack an unsupported type \[ec4cfdc] \[ae11490]

### Deprecated

- \[dep] Server: deprecate `:?unauthorized-fn` in favour of the more general `:reject-fn`. Existing options all continue to work exactly as before \[2c55ea2]

---

# `v1.21.0` (2025-11-04)

- **Dependency**: [on Clojars](https://clojars.org/com.taoensso/sente/versions/1.21.0)
- **Versioning**: [Break Versioning](https://www.taoensso.com/break-versioning)

Sente v1.21 is a **major release** with many improvements! It includes **breaking changes** for some users. Please report any unexpected problems to the [Slack channel](http://taoensso.com/sente/slack) or [GitHub](https://github.com/taoensso/sente/issues). A big thanks to all contributors and testers on this release! 🙏

\- [Peter Taoussanis](https://www.taoensso.com)

Quick highlights:

- [Support](https://github.com/taoensso/sente/issues/470) for **binary serialization**, and a new high-speed MessagePack [implementation](https://github.com/taoensso/sente/commit/757ebd26e96762d25ab1153ab1ffbe0063027b16) ([benchmarks](https://github.com/taoensso/sente/wiki/5-Packers#which-to-use))
- [Support](https://github.com/taoensso/sente/commit/f8a3fad4856a78f341679e5e80ce3bdad7498952) for **binary compression**, and a new gzip [implementation](https://cljdoc.org/d/com.taoensso/sente/CURRENT/api/taoensso.sente.packers.gzip)
- **Smaller dependency** \[4864926] \[6a7a609]
- **Improved reliability** under load \[173652d] \[49000db] \[71e7bb0]
- Pluggable un+structured logging via [Trove](https://www.taoensso.com/trove) \[4864926]
- Many small fixes and improvements

As always thank you to any contributors! In particular thank you to @rosejn, @edma2, and @pkcsecurity on whose [work](https://github.com/rosejn/msgpack-cljc) Sente's new MessagePack implementation is based 🙏

## Since `v1.21.0-RC3` (2025-10-11)

No changes (same as RC3).

## Since `v1.20.0` (2024-12-31)

### Changes (please check!)

- **➤ \[mod] [BREAKING]** [#472] Switch logging: [Timbre](https://www.taoensso.com/timbre) -> [Trove](https://www.taoensso.com/trove) \[4864926]
- **➤ \[mod] [BREAKING]** Make packers more flexible \[f8a3fad]
- **➤ \[mod] [BREAKING]** Increase default `:ws-ping-timeout-ms` (5->10 secs) \[147fbdd]
- \[mod] [#455] Halve given `ws-kalive-ms` \[49000db]
- \[mod] Drop Clojure v1.10 testing \[648ac31d]
- \[mod] Make Java WS client optional \[6a7a609]
- \[mod] [#462] Don't throw by default on Ajax read timeouts \[fb30404]
- \[mod] Enable WebSocket ping timeout by default \[71e7bb0]
- \[mod] Change default WebSocket binary type (blob->arraybuffer) \[02da98e]
- \[mod] Remove experimental, undocumented `cb-chan-as-fn` \[71db112]
- \[mod] Remove long-vestigial legacy pack code \[cf2a149]

### Fixes

- \[fix] [#471] Switch to custom lightweight timer implementation \[173652d]
- \[fix] [#466] Fix support for Jetty 12 community adapter (@aiba) \[d16bb6c]
- \[fix] \[#464] \[#325] Fix option to use custom WebSocket constructor (@iarenaza) \[07a9bd9]
- \[fix] \[#475] \[#476] Fix bad WebSocket close call args \[2120b136]

### New

- \[new] [#470] Add new binary [MessagePack packer](https://github.com/taoensso/sente/blob/a8de08f26cf739512d249dc88bc98c33a9992bcf/src/taoensso/sente/packers/msgpack.cljc#L8) \[757ebd2]
- \[new] Add MessagePack packer to [example project](https://github.com/taoensso/sente/tree/master/example-project) \[e88a17f]
- \[new] \[#477] Add [gzip-wrapping packer](https://cljdoc.org/d/com.taoensso/sente/CURRENT/api/taoensso.sente.packers.gzip) \[956268c8]
- \[new] [#467] Allow `:csrf-token-fn` to return `:sente/skip-CSRF-check` \[8aae3d0]
- \[new] [#467] Make `cb-error?`, `cb-success?` available to Clj code \[08e8b3e]
- \[new] [#462] Keep Ring request in Ajax channel \[01a41a3]
- \[new] \[#474] Add UUID support to [Msgpack packer](https://cljdoc.org/d/com.taoensso/sente/CURRENT/api/taoensso.sente.packers.msgpack) (@jrgvf) \[2fdd8f82]
- \[new] \[#476] Make it easier to test server restarts \[f292180b]
- \[new] Update ref example to add dynamic packer \[cd98db7]
- \[new] Update ref example logging \[85b3e8a]
- \[doc] Document limitations on event ordering \[532064d]
- \[doc] Clarify client-side send-fn args \[1feca6f]
- \[doc] Add [packer info](https://github.com/taoensso/sente/wiki/5-Packers) to wiki \[08dc349c]

---

# `v1.21.0-RC3` (2025-10-11)

- **Dependency**: [on Clojars](https://clojars.org/com.taoensso/sente/versions/1.21.0-RC3)
- **Versioning**: [Break Versioning](https://www.taoensso.com/break-versioning)

## Since `v1.21.0-RC2` (2025-09-05)

- \[fix] \[#475] \[#476] Fix bad WebSocket close call args \[2120b136]
- \[new] \[#477] Add [gzip-wrapping packer](https://cljdoc.org/d/com.taoensso/sente/CURRENT/api/taoensso.sente.packers.gzip) \[956268c8]
- \[new] \[#476] Make it easier to test server restarts \[f292180b]
- \[new] \[#474] Add UUID support to [Msgpack packer](https://cljdoc.org/d/com.taoensso/sente/CURRENT/api/taoensso.sente.packers.msgpack) (@jrgvf) \[2fdd8f82]
- \[doc] Add [packer info](https://github.com/taoensso/sente/wiki/5-Packers) to wiki \[08dc349c]
- \[mod] Drop Clojure v1.10 testing \[648ac31d]

---

# `v1.21.0-RC2` (2025-09-05)

- **Dependency**: [on Clojars](https://clojars.org/com.taoensso/sente/versions/1.21.0-RC2)
- **Versioning**: [Break Versioning](https://www.taoensso.com/break-versioning)

Like `v1.21.0-RC1` but adds some performance improvements and fixes to Sente's new experimental [binary serialization](https://cljdoc.org/d/com.taoensso/sente/CURRENT/api/taoensso.sente.packers.msgpack).

---

# `v1.21.0-RC1` (2025-09-02)

- **Dependency**: [on Clojars](https://clojars.org/com.taoensso/sente/versions/1.21.0-RC1)
- **Versioning**: [Break Versioning](https://www.taoensso.com/break-versioning)

Sente v1.21 is a **major release** with many improvements! It includes **breaking changes** for some users. Please report any unexpected problems to the [Slack channel](http://taoensso.com/sente/slack) or [GitHub](https://github.com/taoensso/sente/issues) 🙏

\- [Peter Taoussanis](https://www.taoensso.com)

Quick highlights:

- Adds [support](https://github.com/taoensso/sente/issues/470) for **high-speed binary serialization**
- Adds support for **compression** (WebSockets + Ajax) \[f8a3fad]
- **Smaller dependency** \[4864926] \[6a7a609]
- **Improved reliability** under load \[173652d] \[49000db] \[71e7bb0]
- Pluggable logging via [Trove](https://www.taoensso.com/trove) \[4864926]
- Many small fixes and improvements

As always thank you to any contributors! In particular thank you to @rosejn, @edma2, and @pkcsecurity on whose [work](https://github.com/rosejn/msgpack-cljc) Sente's new MessagePack implementation is based 🙏 

## Since `v1.21.0-beta2` (2025-07-04)

- \[mod] Increase default `:ws-ping-timeout-ms` (5->10 secs) \[147fbdd]
- \[new] [#470] Add new binary [MessagePack packer](https://github.com/taoensso/sente/blob/a8de08f26cf739512d249dc88bc98c33a9992bcf/src/taoensso/sente/packers/msgpack.cljc#L8) \[757ebd2]
- \[new] Add MessagePack packer to [example project](https://github.com/taoensso/sente/tree/master/example-project) \[e88a17f]
- \[fix] Trace-level Trove logs shouldn't show by default in JS console
- \[fix] Improve async packer error handling \[3292847]
- \[doc] Clarify client-side send-fn args \[1feca6f]

## Since `v1.20.0` (2024-12-31)

### Changes

- **➤ \[mod] [BREAKING]** [#472] Switch logging: Timbre -> Trove \[4864926]
- **➤ \[mod] [BREAKING]** Make packers more flexible \[f8a3fad]
- **➤ \[mod] [BREAKING]** Increase default `:ws-ping-timeout-ms` (5->10 secs) \[147fbdd]
- \[mod] [#455] Halve given `ws-kalive-ms` \[49000db]
- \[mod] Make Java WS client optional \[6a7a609]
- \[mod] [#462] Don't throw by default on Ajax read timeouts \[fb30404]
- \[mod] Enable WebSocket ping timeout by default \[71e7bb0]
- \[mod] Change default WebSocket binary type (blob->arraybuffer) \[02da98e]
- \[mod] Remove experimental, undocumented `cb-chan-as-fn` \[71db112]
- \[mod] Remove long-vestigial legacy pack code \[cf2a149]

### Fixes

- \[fix] [#471] Switch to custom lightweight timer implementation \[173652d]
- \[fix] [#466] Fix support for Jetty 12 community adapter (@aiba) \[d16bb6c]
- \[fix] \[#464] \[#325] Fix option to use custom WebSocket constructor (@iarenaza) \[07a9bd9]

### New

- \[new] [#470] Add new binary [MessagePack packer](https://github.com/taoensso/sente/blob/a8de08f26cf739512d249dc88bc98c33a9992bcf/src/taoensso/sente/packers/msgpack.cljc#L8) \[757ebd2]
- \[new] Add MessagePack packer to [example project](https://github.com/taoensso/sente/tree/master/example-project) \[e88a17f]
- \[new] [#467] Allow `:csrf-token-fn` to return `:sente/skip-CSRF-check` \[8aae3d0]
- \[new] [#467] Make `cb-error?`, `cb-success?` available to Clj code \[08e8b3e]
- \[new] [#462] Keep Ring request in Ajax channel \[01a41a3]
- \[new] Update ref example to add dynamic packer \[cd98db7]
- \[new] Update ref example logging \[85b3e8a]
- \[doc] Document limitations on event ordering \[532064d]
- \[doc] Clarify client-side send-fn args \[1feca6f]

---

# `v1.21.0-beta2` (2025-07-04)

- **Dependency**: [on Clojars](https://clojars.org/com.taoensso/sente/versions/1.21.0-beta2)
- **Versioning**: [Break Versioning](https://www.taoensso.com/break-versioning)

This is a **major release** with many improvements! It includes **breaking changes** for some users. It's intended for early testing, and may not yet be suitable for production.

Please report any unexpected problems to the [Slack channel](http://taoensso.com/sente/slack) or [GitHub](https://github.com/taoensso/sente/issues) 🙏

\- [Peter Taoussanis](https://www.taoensso.com)

Quick highlights:

- Adds support for [upcoming](https://github.com/taoensso/sente/issues/470) **high-speed binary serialization** (WebSockets + Ajax) \[f8a3fad]
- Adds support for **compression** (WebSockets + Ajax) \[f8a3fad]
- **Smaller dependency** \[4864926] \[6a7a609]
- **Improved reliability** under load \[173652d] \[49000db] \[71e7bb0]
- Pluggable logging via [Trove](https://www.taoensso.com/trove) \[4864926]
- Many small fixes and improvements

As always thank you to any contributors! 🙏

## Since `v1.20.0` (2024-12-31)

> See linked commit messages for more info

### Changes

- **➤ \[mod] [BREAKING]** [#472] Switch logging: Timbre -> Trove \[4864926]
- **➤ \[mod] [BREAKING]** Make packers more flexible \[f8a3fad]
- \[mod] [#455] Halve given `ws-kalive-ms` \[49000db]
- \[mod] Make Java WS client optional \[6a7a609]
- \[mod] [#462] Don't throw by default on Ajax read timeouts \[fb30404]
- \[mod] Enable WebSocket ping timeout by default \[71e7bb0]
- \[mod] Change default WebSocket binary type (blob->arraybuffer) \[02da98e]
- \[mod] Remove experimental, undocumented `cb-chan-as-fn` \[71db112]
- \[mod] Remove long-vestigial legacy pack code \[cf2a149]

### Fixes

- \[fix] [#471] Switch to custom lightweight timer implementation \[173652d]
- \[fix] [#466] Fix support for Jetty 12 community adapter (@aiba) \[d16bb6c]
- \[fix] \[#464] \[#325] Fix option to use custom WebSocket constructor (@iarenaza) \[07a9bd9]

### New

- \[new] [#467] Allow `:csrf-token-fn` to return `:sente/skip-CSRF-check` \[8aae3d0]
- \[new] [#467] Make `cb-error?`, `cb-success?` available to Clj code \[08e8b3e]
- \[new] [#462] Keep Ring request in Ajax channel \[01a41a3]
- \[new] Update ref example to add dynamic packer \[cd98db7]
- \[new] Update ref example logging \[85b3e8a]
- \[doc] Document limitations on event ordering \[532064d]

---

# `v1.20.0` (2024-12-31)

- **Dependency**: [on Clojars](https://clojars.org/com.taoensso/sente/versions/1.20.0)
- **Versioning**: [Break Versioning](https://www.taoensso.com/break-versioning)

This is a major **non-breaking maintenance and feature release**. As always, **please report any unexpected problems** 🙏 - [Peter Taoussanis](https://www.taoensso.com)

Happy holidays everyone! 🎄🫶

## Since `v1.20.0-RC1` (2024-10-28)

> No breaking changes intended

* **\[fix]** [#458] Fix React Native build: catch invalid call \[4e3f16c]
* **\[new]** [#447] [Community adapters] Support both Jetty 11 and 12 (@stefanroex) \[79c784d]
* **\[new]** [#447] [Community adapters] Improve error message on Ajax read timeouts \[9da662c]
* **\[doc]** [Community adapters] Improve constructor docstrings \[1c7a93c]

## Since `v1.19.2` (2023-08-30)

> No breaking changes intended

### Changes

* **\[mod]** [#440] Decrease log level of noisy ws-ping events (@jwr) \[4241e6c]
* **\[mod]** Tune send backoff time \[84e8b2a]

### Fixes

* **\[fix]** [#448] [#453] Fix NodeJS build: don't add `beforeunload` event listener (@theasp) \[dc6b34e]
* **\[fix]** [#458] Fix React Native build: catch invalid call \[4e3f16c]
* **\[fix]** [#445] [#444] [Community adapters] Undertow: remove invalid option (@danielsz) \[55167f5]

### New

* **\[new]** [#447] [Community adapters] Add Jetty 11/12 adapter (@alexandergunnarson) \[8ecb2d9]
* **\[doc]** [Community adapters] Improve constructor docstrings \[1c7a93c]
* **\[doc]** [#439] Add guidance on large transfers \[513a42d]

---

# `v1.20.0-RC1` (2024-10-28)

- **Dependency**: [on Clojars](https://clojars.org/com.taoensso/sente/versions/1.20.0-RC1)
- **Versioning**: [Break Versioning](https://www.taoensso.com/break-versioning)

This is a major **non-breaking maintenance and feature release**. As always, **please report any unexpected problems** 🙏 - [Peter Taoussanis](https://www.taoensso.com)

## Changes since `v1.19.2` (2023-08-30)

* \[mod] [#440] Decrease log level of noisy ws-ping events (@jwr) [4241e6c]
* \[mod] Tune send backoff time [84e8b2a]

## Fixes since `v1.19.2` (2023-08-30)

* \[fix] [#448] [#453] Don't add `beforeunload` event listener when running inside NodeJS (@theasp) [dc6b34e]
* \[fix] [#445] [#444] [Community adapters] Undertow: remove invalid option (@danielsz) [55167f5]

## New since `v1.19.2` (2023-08-30)

* \[new] [#447] [Community adapters] Add Jetty 11 adapter (@alexandergunnarson) [8ecb2d9]
* \[doc] [#439] Add guidance on large transfers [513a42d]
* Update several dependencies

---

# `v1.19.2` (2023-08-30)

> 📦 [Available on Clojars](https://clojars.org/com.taoensso/sente/versions/1.19.2)

Identical to `v1.19.1`, but includes a hotfix (dbb798a) for [#434] to remove the unnecessary logging of potentially sensitive Ring request info when connecting to a server without a client id.

This should be a safe update for users of `v1.19.x`.

---

# `v1.19.1` (2023-07-18)

> 📦 [Available on Clojars](https://clojars.org/com.taoensso/sente/versions/1.19.1)

Identical to `v1.19.0`, but synchronizes Encore dependency with my recent library releases (Timbre, Tufte, Sente, Carmine, etc.) to prevent confusion caused by dependency conflicts.

This is a safe update for users of `v1.19.0`.

---

# `v1.19.0` (2023-07-13)

> 📦 [Available on Clojars](https://clojars.org/com.taoensso/sente/versions/1.19.0)

This is intended as a **non-breaking maintenance release**, but it touches a lot of code so **please keep an eye out** for (and let me know about) any unexpected problems - thank you! 🙏

**Tip**: the [reference example](https://github.com/taoensso/sente/tree/master/example-project) includes a number of tools to help test Sente in your environment.

## Fixes since `v1.18.1`

* 0dc8a12 [fix] [#431] Some disconnected user-ids not removed from `connected-uids`

## New since `v1.18.1`

* e330ef2 [new] Allow WebSocket constructors to delay connection
* 6021258 [new] [example] Misc improvements to example project
* d0fd918 [new] Alias client option: `:ws-kalive-ping-timeout-ms` -> `:ws-ping-timeout-ms`
* GraalVM compatibility is now tested during build

---

# `1.18.1` (2023-07-04)

> 📦 [Available on Clojars](https://clojars.org/com.taoensso/sente/versions/1.18.1)

This is an important **hotfix release**, please update if you're using `v1.18.0`.

## Fixes since `v1.18.0`

* ad62f1e [fix] Ajax poll not properly timing out
* 1d15fe5 [fix] [#430] `[:chsk/uidport-close]` server event not firing

## New since `v1.18.0`

* 5c0f4ad [new] [example] Add example server-side uidport event handlers

---

# `v1.18.0` (2023-06-30)

> 📦 [Available on Clojars](https://clojars.org/com.taoensso/sente/versions/1.18.0)

Same as `v1.18.0-RC1`, except for:

* 7889a0b [fix] [#429] Bump deps, fix possible broken cljs builds

---

# Earlier releases

See [here](https://github.com/taoensso/sente/releases) for earlier releases.
