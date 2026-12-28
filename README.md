# singbox-build

定时构建以下项目的最新稳定版与最新预发布版，并在各自的上游构建标签基础上额外启用 `with_v2ray_api`（V2Ray gRPC 统计 API）和 `with_naive_outbound`（NaiveProxy outbound）：

- [sing-box](https://github.com/SagerNet/sing-box)
- [mbox](https://github.com/enfein/mbox)

Scheduled Linux builds of the latest stable and pre-release versions of sing-box and mbox, with `with_v2ray_api` and `with_naive_outbound` enabled on top of each source's default build tags.

## 构建配置

sing-box 使用本仓库维护的上游默认标签，并追加 `with_v2ray_api`、`with_naive_outbound`、`with_purego`：

```
with_gvisor,with_quic,with_dhcp,with_wireguard,with_utls,with_acme,with_clash_api,with_tailscale,with_v2ray_api,with_naive_outbound,with_purego
```

mbox 使用对应版本的 `release/DEFAULT_BUILD_TAGS_OTHERS` 和 `release/LDFLAGS`，并在构建标签中追加 `with_v2ray_api`、`with_naive_outbound`、`with_purego`。

`with_purego` 让 NaiveProxy outbound 在 `CGO_ENABLED=0` 下可用。每个 Linux 归档会附带对应架构的 `libcronet.so`，运行时需与 `sing-box` 放在同一目录（或系统库路径）。

## 产物

两个独立 workflow 每天检查一次对应上游的最新 release 与最新 pre-release。尚未发布的版本会自动构建并发布到 [Releases](../../releases)，预发布版本会带 pre-release 标记。

sing-box 保留上游 tag，例如 `v1.13.0`：

- `sing-box-<version>-linux-amd64.tar.gz`
- `sing-box-<version>-linux-arm64.tar.gz`

mbox 使用带来源前缀的 tag，例如 `mbox-v1.13.13`：

- `mbox-<version>-linux-amd64.tar.gz`
- `mbox-<version>-linux-arm64.tar.gz`

归档内的可执行文件仍命名为 `sing-box`。

每个 Release 均包含对应两个归档的 `checksums.sha256`。也可在 Actions 页面分别手动触发 workflow。

## Patched build

`build-patched.yml` builds the upstream release named in `UPSTREAM_PATCHED`
with every file of `patches/` applied, in the order of their names, and
releases it under `<tag>+sb.<N>` (for example `v1.14.11+sb.5`). `N` is the
patch level the patches carry — each patch's header ends its first line with
`(patch level sb.<N>)`, and the release uses the highest.

The patched release ships the same build tags and archive layout as the plain
build, so it is a drop-in replacement for the plain release of the same tag;
the only differences are the applied patches and the `+sb.<N>` build metadata
the binary reports (`sing-box version 1.14.11+sb.5`). The version metadata is
set at build time through `-ldflags -X .../constant.Version=`, not by a patch,
so the patches change only behaviour. A configuration for the plain build works
unchanged; one that uses `v6_only` (see `0005` below) needs a patched build.

The patches in this build, in the order they are applied:

- `0001-no-early-conn-write-wait.patch` (since `sb.1`): an outbound whose
  handshake travels with its first write no longer waits up to 300ms for the
  client's first payload. Connections to servers that speak first (SSH, SMTP,
  MySQL) get their first byte without that delay.
- `0002-snell-inbound-read-deadline.patch` (since `sb.2`): a TCP connection to a
  Snell inbound is no longer dropped when a `sniff` rule is in effect and the
  client's first payload arrives in pieces with a pause in the middle of a
  record.
- `0003-shadowsocks-half-close.patch` (since `sb.3`): a TCP connection through
  Shadowsocks is no longer cut when one side ends its sending first. A client
  that does so behind a Shadowsocks outbound gets the whole answer instead of a
  truncated one that ends normally; a destination that does so behind a
  Shadowsocks inbound still gets the rest of the upload, and the client gets its
  answer. Its header was corrected at `sb.4` and says how; the diffs are those of
  `sb.3`.
- `0004-quic-inbound-half-close.patch` (since `sb.4`): a TCP connection through a
  Hysteria2 or TUIC inbound is no longer cut when the destination ends its
  sending first. The destination still gets the rest of the upload, and the
  client gets its answer. What the client's own core closes whole is not covered:
  sing-box as the client does so when the application ends its sending first.
- `0005-listen-v6-only.patch` (since `sb.5`): a new listen field, `v6_only`. An
  inbound that listens on `::` and has it set to `true` answers on IPv6 only, so
  another inbound can listen on one IPv4 address of the same port. Without the
  field nothing changes: `::` takes IPv4 as well. The plain build refuses a
  configuration that carries the field.

Each `patches/*.patch` header explains what it changes, why, and the upstream
release it was made against (`Upstream: SagerNet/sing-box <tag>`). sing-box is
fetched by its release tag, which the Go checksum database verifies for the
consumer, so the header names the tag and no commit. `git apply` skips the
header text and applies the diffs below it.

`0004` is made against a module sing-box builds with, not against sing-box: its
header names it as well (`Module: <path> <version>`). To build it by hand, apply
it to a copy of that module and point sing-box's `go.mod` at the copy with
`go mod edit -replace`; `go.sum` stays as it is.

Run the workflow by hand (Actions → "Build patched sing-box" → Run workflow).
Leave `publish` off for a dry build kept as a run artifact; turn it on to
create the release. A release tag is published once — other patch contents
need a new patch level, which makes a new tag.

The release attaches, besides the two `linux-<arch>` archives and
`checksums.sha256`, a byte-for-byte copy of each `patches/*.patch`, so a
consumer can check the published build was made from exactly these patches.

### Patched mbox

`build-patched-mbox.yml` does the same for mbox: it builds the upstream release
named in `UPSTREAM_PATCHED_MBOX` with every file of `patches-mbox/` applied and
releases it under `mbox-<tag>+sb.<N>` (for example `mbox-v1.13.13+sb.1`). Its
patches and patch levels are its own; those of `patches/` are made against
sing-box and are not in this build. The header of each names the release it was
made against (`Upstream: enfein/mbox <tag>`).

- `0001-listen-v6-only.patch` (since `sb.1`): the same `v6_only` listen field as
  sing-box's `0005` above. The mieru inbound does not look at it.

The build tags and the Go version are those of the plain `mbox-v1.13.13` release,
which has no NaiveProxy outbound; the archive holds the binary alone, without
`libcronet.so`. When `UPSTREAM_PATCHED_MBOX` moves to a release whose plain build
has NaiveProxy, take the tags, `libcronet.so` and the Go version from that plain
build again.
The binary is still named `sing-box` and reports
`sing-box version 1.13.13+sb.1`.

Run it by hand in the same way (Actions → "Build patched mbox" → Run workflow).

### New upstream releases

The patched builds do not follow new upstream releases. The scheduled workflows
go on releasing the plain build of each one; a patched build of it exists only
after the patches were carried over to it, `UPSTREAM_PATCHED` or
`UPSTREAM_PATCHED_MBOX` was changed, and the workflow was run by hand.
