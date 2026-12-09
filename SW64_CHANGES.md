# sw64 (Sunway) support for golang.org/x/net

Adds `linux/sw64` support to `golang.org/x/net`, for the community
`go1.24.6 linux/sw64` toolchain (sw64 is the Sunway/申威 ISA; upstream Go has
no port for it yet).

All changes are additive. Three build-constraint lists gain `sw64`; no
existing architecture changes behaviour.

## Files added

`internal/socket/zsys_linux_sw64.go`, `ipv4/zsys_linux_sw64.go`,
`ipv6/zsys_linux_sw64.go` — cgo-generated (`cgo -godefs defs_linux.go`)
sizes and struct layouts for sw64. sw64 uses the Alpha/OSF-derived ABI, so
`msghdr`/`cmsghdr`/`iovec` and the ipv4/ipv6 filter structs have the 64-bit
Alpha layout rather than the generic one.

These files carry an explicit `//go:build linux && sw64` constraint because
Go does not recognise `_linux_sw64.go` as an implicit GOOS/GOARCH suffix.

`internal/socket/sys_linux_sw64.go` — `recvmmsg`/`sendmmsg` syscall numbers
(`479`/`503`); they are not the `asm-generic` numbers on sw64.

## Files modified (3 lines)

`internal/socket/cmsghdr_linux_64bit.go`, `msghdr_linux_64bit.go`,
`iovec_64bit.go` — add `sw64` to the 64-bit-layout build constraint.

## Validation

Built with `CGO_ENABLED=1` on a real Sunway WX-H8000 (128 cores, kernel 4.19,
glibc 2.28) as part of a full `yaklang` build. The IP/IPv6 socket paths,
`recvmmsg`/`sendmmsg` and control-message handling are exercised by the
engine's network stack.

The `go1.24.6 linux/sw64` toolchain is not part of upstream Go and must be
installed separately; `GOTOOLCHAIN=auto` cannot fetch it.
