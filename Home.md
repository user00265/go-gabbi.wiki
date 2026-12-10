# go-gabbi

go-gabbi is a pure-Go library for the file formats and signing process that TrustedQSL uses
for ARRL's Logbook of the World. It loads callsign certificates, builds certificate requests,
and signs QSO records into the `.tq8` files that go to the service. An optional `service`
subpackage uploads files and fetches certificate status, confirmations and user activity.

This project is independent. It is not affiliated with ARRL, and nothing here claims ARRL's
endorsement. It works with files written by TrustedQSL, and its output is meant for upload to
ARRL's Logbook of the World.

The pages below describe the library for people who write their own application around it.
Install it with:

```sh
go get github.com/user00265/go-gabbi
```

The API is documented at [pkg.go.dev](https://pkg.go.dev/github.com/user00265/go-gabbi) and is
still settling.

## What it is and is not

- It is a library. There is no binary and no `main` package.
- It reads no files, makes no network calls from the root package, keeps no global state and
  logs nothing. Inputs are byte slices and readers. Outputs are writers and returned values.
- It signs through a `crypto.Signer`, so a key can live in memory, a KMS or an HSM.
- It does not keep your configuration, certificates, private keys, duplicate database or station
  locations. Your application does.
- It does not read ADIF or Cabrillo. You convert your log into `QSO` values.
- It has no user interface, so the dialogs and wizards of TrustedQSL's application are yours to
  build.

## The TrustedQSL version

The pages describe TrustedQSL 2.8.8. The library's tests compare its output with files that
TrustedQSL 2.8.7 and 2.8.8 wrote. TrustedQSL is two programs in one source tree: a library,
`libtqsllib`, in `src/`, and a desktop application in `apps/`. A good part of what a
TrustedQSL user experiences comes from the application. It keeps files, asks questions, checks
input before the library sees it, and decides what to do with an error. go-gabbi replaces the
library. Where your application stands in for TrustedQSL's, it has to do the application's
share.

## The pages

| Page | Covers |
|---|---|
| [Library and application boundary](https://github.com/user00265/go-gabbi/wiki/Library-and-application-boundary) | each duty the library leaves to your application, and what TrustedQSL's application does for it |
| [Stations](https://github.com/user00265/go-gabbi/wiki/Stations) | the station location wizard, and `Station`, `ValidateStation` and `UnselectedStationFields` |
| [Signing and duplicates](https://github.com/user00265/go-gabbi/wiki/Signing-and-duplicates) | batch and interactive signing, the `-a` actions, the duplicate database, `Sign` and `Writer` |
| [Certificate requests and renewal](https://github.com/user00265/go-gabbi/wiki/Certificate-requests-and-renewal) | the request wizard, `BuildRequest`, renewal rules, and `Pair` |
| [Certificates and chain verification](https://github.com/user00265/go-gabbi/wiki/Certificates-and-chain-verification) | importing `.p12` and `.tq6` files, chain checks, expiry, QSO date ranges and superseded certificates |
| [Network service](https://github.com/user00265/go-gabbi/wiki/Network-service) | upload, certificate status, user activity and confirmations, and where the password can leak |
| [Differences from TrustedQSL](https://github.com/user00265/go-gabbi/wiki/Differences-from-TrustedQSL) | each difference listed in the package documentation, with the TrustedQSL source lines |

## How to read the comparisons

A page that covers a workflow shows three things side by side:

1. What TrustedQSL's application does for its user: the dialog or wizard step, and its checks.
2. Which `libtqsllib` functions the application calls to do it.
3. The go-gabbi calls that do the same, as code that compiles, and what your application still
   has to do.

A reference such as `apps/crqwiz.cpp:1575` is a file and a line in the TrustedQSL 2.8.8 source
distribution, whose project, according to its `INSTALL` file, is at
`http://sourceforge.net/projects/trustedqsl/` (`INSTALL:8`). Files under `apps/`
belong to the application and files under `src/` to the library. A range such as
`src/location.cpp:2229-2234` is inclusive.

Code blocks are the bodies of functions. Where a block needs something that you supply, such as
a database, a store or an HTTP client, the sentence after it says what that is.