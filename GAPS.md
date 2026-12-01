# Observed language and library gaps

Pinned compiler: **2026.12.01-6de4aa35c**,
commit **6de4aa35c436a12bb2e4e9549c1af7a7b78863f6**,
SHA-256 **b2d0298f205c2b2193b95b5817522df2026b5e27905643e2d25c6dac5ddb72db**.

This ledger preserves three kinds: **runtime capabilities**, **source forms** and
**reusable source libraries**. Configuration, ownership and inference are source forms;
authority restrictions belong to runtime capabilities.
Counts are integration sites encountered during this run, not a count of every missing
API or a claim that the current rewritten code still fails. Browser defects fixed during
review—CSS arithmetic, specificity, HTTP validation, origin policy and font bounds—are
not language gaps.

## Ranked observed barriers: top ten

| Rank | Kind and missing form | Sites | What it blocked | Smallest witness / current treatment |
| --- | --- | ---: | --- | --- |
| 1 | **Closed** — Runtime: nonblocking/deadline TCP connect | 1 direct connection boundary | Previously required an owned worker to supervise blocking connect | `probes/connect-deadline.lkj` now checks; `Connector.connect_deadline` uses absolute monotonic nanoseconds and returns a blocking owned File. Browser worker unchanged. |
| 2 | **Closed** — Runtime: Unix stream connection by authorized path | 1 | A direct Wayland connection | `probes/unix-socket.lkj` now checks; the published World and Directory `unix_connect` APIs return nonblocking owned Files. Browser bridge unchanged. |
| 3 | **Closed (new API)** — Runtime: descriptor send **and receive** on an owned socket | 2 boundaries | Sending the wl_shm backing file and receiving a compositor keymap | `probes/descriptor-message.lkj` checks `File.send_message` / `receive_message` with owned File vectors and a deadline. The old guessed `send_file` spelling still rejects. Bridge unchanged. |
| 4 | **Changed / partly closed** — Runtime authority: deriving arbitrary destinations without World | 1 | A restricted network grant for user-selected navigation | `probes/tcp-port-authority.lkj` checks runtime numeric IPv4 address selection via `TcpPort.connector`; grants fix each allowed port. `probes/destination-authority.lkj` still rejects arbitrary address/port derivation from Connector. Browser still uses World. |
| 5 | **Open** — Source form, configuration: a cfg(test) helper used by a test | 1 definition, 5 original callers | Normal organization of layout test fixtures | `probes/html-cfg-test.lkj` still rejects E_NAME under native test. Unconditional pure helper remains the workaround. |
| 6 | **Closed** — Source form, ownership: nested view-returning matches across a loop continue | 1 | A natural UTF-8 replacement loop | `probes/html-loop-view.lkj` now checks (formerly E_BORROW); the scoped owned-bool rewrite also checks and is retained. |
| 7 | **Open** — Source form, ownership: temporary slice loan during owner replacement | 1 | Compacting the Wayland incoming byte buffer | `v = v[n..].to_vec()` still rejects E_BORROW in `probes/owner-replacement.lkj`; diagnostic now explicitly recommends an owned copy in a separate lexical block. |
| 8 | **Open** — Source library forwarding: array.to_vec | 2 | Straightforward byte-array copying in HTTP/PNG tests | `b"abc".to_vec()` still rejects in `probes/array-to-vec.lkj`; `b"abc"[..].to_vec()` works. |
| 9 | **Open** — Source form, inference: typed empty slice argument | 2 | Empty argument arrays in protocol test messages | `fn f(_: &[u32]) {}; f(&[])` still rejects in `probes/empty-slice.lkj`; `&[0u32; 0]` works. |
| 10 | **Closed** — Source library: str.split_ascii_whitespace | 1 linked-stylesheet rel-tokenization site | Ordinary ASCII-separated attribute words | `probes/tls-split-ascii-whitespace.lkj` now checks; the explicit ASCII scanner in `css::words` is retained for this repin. |

Repin result: 5 top-ten barriers closed at the language surface, 1 partly closed, and
4 open. Closure means the pinned compiler accepts the witness, not that the browser
has migrated. The capability descriptions were checked against the pinned language
reference; an obsolete guessed API spelling alone is not evidence of a missing facility.
No live Wayland compositor run was performed for this repin.

The direct connect API is now published; this repin does not change browser transport.
Main documents and visible images still use
a same-executable native child and anonymous temporary files. The child records when
connect starts so the parent can enforce a five-second limit while servicing Wayland.
The parent also bounds the total job lifetime and owns cancellation. The stylesheet
batch still has one three-second budget shared by up to four distinct stylesheet URLs.
Its cached results apply in source order within the four-MiB aggregate CSS limit.

The positive `probes/owned-resource-child.lkj` demonstrates `World.executable()`,
`Process.spawn_file`, retained anonymous output files, bounded reads, `Child.try_wait`,
deadline termination/reaping and owned-child cleanup. An empty `Readiness.wait` supplies
the short bounded wait between polls; it needs no child-readiness API or new runtime
capability. This is a native lkjscript resource worker, not an external HTTP/TLS helper.

## Resolved browser blocker: authenticated TLS/PKI

The pinned library still rejects `use std::tls;` in `probes/tls-library.lkj`.
That exact absence remains recorded, but it no longer blocks this browser's HTTPS:
`src/crypto/` now implements reusable authenticated TLS 1.3, X25519, AES-128-GCM,
DER/X.509, system-root chain validation and RSA/P-256/P-384 signatures in lkjscript.
The browser verifies the original URL host and certificate validity against system time
before releasing application data.
No compiler change, new standard-library import or foreign TLS process produced that result.

This is a restricted public-page profile, not complete TLS/certificate-policy coverage.
P-256 key agreement, wider suites, revocation and several certificate constraints remain
unimplemented; unsupported required constraints fail closed. Emitted constant-time
behavior and reliable secret erasure have not been established. See
[the protocol profile](docs/tls-protocol-profile.md),
[certificate policy](docs/tls-x509-profile.md) and
[remaining work](docs/next-tls.md). Reusable source-library packaging is a follow-up;
it is distinct from the retired browser implementation blocker.

## Further encountered gaps and limits

| Rank | Kind / form | Sites | Consequence and supported route |
| --- | --- | ---: | --- |
| 11 | Source form: named function item as a Result callback | 1 resource-worker I/O helper | `result.map_err(io_error)` rejects with E_TYPE in `probes/function-item-map-err.lkj`; the explicit typed closure in `probes/function-item-map-err-workaround.lkj` is accepted. |
| 12 | Source library forwarding: String.strip_prefix and String.parse | 2 | Use an explicit `as_str()` view. Negatives: `probes/string-strip-prefix.lkj` and `probes/pages-net-string-parse.lkj`; the latter accepts in `pages-net-accepted.lkj`. |
| 13 | Source library: shaping, bidi and fallback fonts | 1 text pipeline | Unicode decoding and cmap lookup work, but complex scripts and missing characters need reusable layout/fallback libraries. No new OS authority is needed for those algorithms. |
| 14 | Source library and input authority: XKB/IME | 1 keyboard pipeline | Physical US-key text input is implemented. The pinned descriptor API is now present, but full keyboard text still needs browser keymap receive integration, a source keymap/text implementation and later IME protocol work. |
| 15 | Runtime: writable shared region | 0 required; 1 proposed optimization | `file.map_writable()` rejects in `probes/writable-mapping.lkj`. The working browser uses seek/write plus release ownership, so this is not a first-window blocker. |
| 16 | Runtime: IPv6/UDP | 1 HTTP address parser, 1 DNS design choice | The pin exposes numeric IPv4 TCP; IPv6 value types are available, but not IPv6/UDP transport in the published capability surface. This browser uses DNS over TCP. |
| 17 | Source form policy: string views in owned arrays | 2: image fixtures and list marker strings | Static `[&str; N]` rejects with E_BORROW in `image-view-array.lkj`; an owned `Vec<String>` is explicit and accepted in `image-owned-vec-workaround.lkj`. |
| 18 | Source library: owned-array IntoIterator | 1 image fixture loop | `[String; N]` in a for loop rejects E_TRAIT in `image-owned-array-iteration.lkj`; the owned vector probe is accepted. |
| 19 | Source inference: String/view comparison after a match and loop | 1 CSS attribute matcher | The thirteen-line `string-match-loop-compare.lkj` rejects E_TYPE. Its `item.as_str() == desired` counterpart accepts. Ordinary isolated String comparisons can work; this is the precise inference context. |
| 20 | Source inference: late binding and collection element type | 2 stylesheet helpers | `pages-net-late-type.lkj` needs an explicit `String`; `pages-net-collection-type.lkj` needs `Vec<String>`. Both supported spellings are in `pages-net-accepted.lkj`. |

Runtime font parsing, PNG/DEFLATE, JPEG/GIF, gzip and text decoding, HTTP client framing,
HTML, layout and TLS/PKI were missing reusable components at the beginning of their
respective slices. They are now ordinary lkjscript modules here. They
did not require another language or compiler changes. CFF outlines, additional PNG formats,
full HTML recovery and wider CSS remain application/library work, detailed in the module docs.

## Exact distinction for the loop refusal

The earlier `probes/loop-view.lkj` has always been **accepted**. It omits the outer
Result match. The formerly rejecting case has an outer UTF-8 Result, a loop in the
Err arm, and another view-returning Result match whose success arm continues the loop.
No mutation of the input or live bound payload reference is needed. Both this case and
the scoped rewrite now check on the pinned compiler.

Run `sh tools/probe-gaps.sh` to reproduce the remaining compiler refusals, the former
gaps that now check, and the accepted source rewrites. The separate owned-child capability witness is executable with:

```sh
.toolchain/lkjscript build probes/owned-resource-child.lkj -o target/browser-owned-resource-child
target/browser-owned-resource-child
```

The broader standard-library absence for shaping/IME is a design inventory, not a fabricated
compiler error.

## Temporary bridge and its removal

`bridge/byte_descriptor_bridge.c` is a freestanding syscall-only transport. It opens one
explicit Unix socket and the supplied frame file, binds a fresh loopback TCP port, forwards
opaque payloads, attaches that descriptor when the browser requests it and closes received
descriptors. It neither recognizes a Wayland opcode nor parses, lays out, decodes or paints
a page. It has no libc, Wayland library, font library or codec dependency.

The native lkjscript program owns Wayland IDs/state, registry binding, xdg-shell, shm buffers,
release tracking, cursor data, pointer/keyboard decoding, HTTP/DNS/TLS and certificate
authentication, HTML/CSS, layout, glyph rasterization and every pixel. The bridge is an acknowledged exception to a wholly-lkjscript
launch path.

The published replacement shape is `directory.unix_connect("wayland-0")`,
`File.send_message(bytes, files, deadline)`, and
`File.receive_message(&mut bytes, descriptor_limit, deadline)`. The contract consumes
sent owners on every outcome and closes excess received descriptors on truncation.
A positive partial send transfers rights once. Frame pixels can keep using existing
file writes. A separate migration must verify the event-loop and descriptor lifecycle.

## Opinions for the language streams

NEXT: Evaluate replacing the temporary Wayland transport bridge with the now-published
confined Unix connect and typed descriptor-message APIs; retain exact partial-send and
ownership handling. Evaluate deadline connect in the existing owned network worker.

OPINION: Defer writable shared mapping behind those capabilities. Current file writes and
release tracking already prove correct wl_shm presentation.

NEXT: Evaluate whether a set of explicit TcpPort grants suffices for restricted browser
navigation. Arbitrary port selection without World remains open.

OPINION: Support cfg(test) while compiling test entries, and consistently exclude test-only
bodies during ordinary builds. The small helper/test example is enough to expose the current
source-configuration restriction.

OPINION: The loop-backedge witness now checks. Owner replacement remains refused; retain
the lexical-block rewrite and useful fix-its; no unsafe escape or weaker ownership rule is needed.

OPINION: Array-to-slice forwarding, typed empty-slice inference and String-to-str forwarding
remain small high-frequency conveniences. The ASCII-whitespace iterator now checks.
These forms matter to large source programs but did not stop this browser.

OPINION: Package the now-working TLS/PKI modules as reviewed reusable lkjscript library
work; keep their restricted profile and cryptographic assurance limits explicit. Shaping
and keymaps remain source-library work. Keep browser implementation defects in this
repository rather than presenting them as compiler defects.

## Pages slice checkpoint

The ten-page work retained the same published pin and unchanged byte/descriptor bridge.
No new runtime capability was required for JPEG/GIF, compressed HTTP, text encodings,
stylesheet imports, table spans, monospace typefaces or cached semantic layout.
The small source restrictions above have rejecting witnesses and explicit accepted
rewrites; none was hidden behind another language.

The 2026-12-02 repin checks published deadline connect and Unix/descriptor capabilities
without changing browser behavior. Ranks 1–3 are closed at the language surface;
removing the bridge and revisiting network authority are separate browser work.
