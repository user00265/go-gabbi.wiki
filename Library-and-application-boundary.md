# Library and application boundary

TrustedQSL is a library (`libtqsllib`, in `src/`) and a desktop application (in `apps/`)
shipped together. The application keeps files, shows dialogs and wizards, checks what the
user typed, and decides what to do with an error. go-gabbi reimplements the library side
and leaves the application side to your program. This page lists each duty that falls to
you, what TrustedQSL's application does for it, and what you do with go-gabbi.

All TrustedQSL citations are to version 2.8.8. See [Home](https://github.com/user00265/go-gabbi/wiki/Home)
for how to read the comparisons.

## What the library keeps no copy of

The root package reads no files, makes no network calls, keeps no global state and logs
nothing. Everything below lives in your application:

- the TrustedQSL configuration (bands, modes, DXCC entities, station fields, signature spec);
- callsign certificates, the CA chain and the private keys;
- the duplicate database;
- station locations;
- any custom mode map.

Each function takes bytes, readers or values and returns values or writes to an `io.Writer`.

## Overview

| Duty | TrustedQSL application | Your application |
|---|---|---|
| Configuration | downloads, stores and re-reads `config.tq6` | [`ParseConfig`](https://pkg.go.dev/github.com/user00265/go-gabbi#ParseConfig) |
| Log conversion | reads ADIF or Cabrillo | build [`QSO`](https://pkg.go.dev/github.com/user00265/go-gabbi#QSO) and `Station` values |
| Subdivision | the wizard stops the first Next | ask, using `UnselectedStationFields` |
| Grid square | wizard checks form, warns on fit, stops the first Next | `ValidateStation`, then your own fit check |
| Credentials | key store and certificate list | order the `[]Credential` you pass |
| Signing output | writes and deletes the output file | discard the output unless `Report.Commit` |
| Duplicate store | `uploaded.db` and its transaction | implement `DupeStore` |
| Certificate requests | wizard checks, key kept in key store | run the checks, keep the key |
| Renewal warning | help page text | show `RenewalWarning` |
| Network | libcurl, TLS retry, prompts | pass your own `*http.Client` |

## Configuration

TrustedQSL's application fetches the configuration from `https://lotw.arrl.org/lotw/config.tq6`
and checks the version at `https://lotw.arrl.org/lotw/config_xml_version`
(`apps/tqsl_prefs.h:77-78`). `MyFrame::UpdateConfigFile` writes the download to `config.tq6`
in TrustedQSL's base directory (`apps/tqsl.cpp:3751-3759`) and imports it with
`tqsl_importTQSLFile` (`apps/tqsl.cpp:3786`). It reads the installed version with
`tqsl_getConfigVersion` (`apps/tqsl.cpp:4392`).

A user's custom mode map lives in TrustedQSL's settings. `init_modes` reads the `/modeMap`
section, drops an entry that has the name of a standard mode with a warning, and passes the
rest to `tqsl_setADIFMode` (`apps/tqsl.cpp:683-712`).

go-gabbi embeds no configuration and has no download function. Fetch and store the file
yourself, following the steps in the
[`ParseConfig`](https://pkg.go.dev/github.com/user00265/go-gabbi#ParseConfig) documentation,
then parse the stored bytes. Add a custom mode map with
[`Config.WithModeMap`](https://pkg.go.dev/github.com/user00265/go-gabbi#Config.WithModeMap).
It accepts a key equal to a standard mode name, so check that first if you want
TrustedQSL's behavior.

Your application supplies `storedConfig`, the bytes of a `config.tq6` or `config.xml` it
saved earlier.

```go
cfg, err := gabbi.ParseConfig(bytes.NewReader(storedConfig))
if err != nil {
        return nil, err
}
return cfg.WithModeMap(map[string]string{"VARA": "DATA"})
```

## Log conversion

The application opens the log with TrustedQSL's Cabrillo converter and falls back to the ADIF
converter (`apps/tqsl.cpp:2286-2290`). Unless the user chose to ignore station data in the
log, the converter also compares the log's `MY_CALL` and `MY_DXCC` with the certificate and
builds a new station record when the `MY_*` fields change
(`src/tqslconvert.cpp:1582-1621`, `1806-1810`). One signing run can therefore carry several
stations.

go-gabbi has no log reader. You turn each log record into a `QSO` and pass the `Station` for
it, `MY_*` values included. One
[`Sign`](https://pkg.go.dev/github.com/user00265/go-gabbi#Sign) call takes one `Station`, so a
log whose records carry different `MY_*` values needs one run per station. A `Writer` takes the
`Station` with each QSO. [Signing and duplicates](https://github.com/user00265/go-gabbi/wiki/Signing-and-duplicates)
shows the calls.

## Subdivision

When a field that the configuration flags as "must be selected" has no value, the station
wizard's validation produces the message `You must select a %hs`
(`apps/tqslwiz.cpp:1199-1206`). Its handler for the Next button stops the first Next for
any validation message. The first Next with the grid text unchanged is stopped and arms an
override, and the Next after that goes on (`apps/tqslwiz.cpp:1264-1282`). This is read
from the code and has not been run. TrustedQSL's library accepts a station without the
field: saving checks only the name, and an unselected list field is written as empty text
(`src/location.cpp:3540-3596`, `3469-3484`). go-gabbi accepts it too. In TrustedQSL's
configuration 11.35 the flagged fields are `US_STATE`, `CA_PROVINCE`, `JA_PREFECTURE` and
`FI_KUNTA` (`src/config.xml:713`, `809`, `3135`, `7451`): the US state, Canadian province,
Japanese prefecture and Finnish kunta.

[`Config.UnselectedStationFields`](https://pkg.go.dev/github.com/user00265/go-gabbi#Config.UnselectedStationFields)
returns the ids of those fields. A station without one still validates and signs, so asking
is your job. The [Stations](https://github.com/user00265/go-gabbi/wiki/Stations) page has the
full sequence.

## Grid square

The wizard splits the grid field on commas, passes each token to `tqsl_verifyGridFormat`
and shows a message for a bad form (`apps/tqslwiz.cpp:1038-1085`). It then checks the grid
against the entity and primary subdivision with `tqsl_validateVUCCGrid` and shows a warning
that ends `Click 'Next' again to use it anyway` (`apps/tqslwiz.cpp:1097-1135`). The Next
handler is the one described above (`apps/tqslwiz.cpp:1264-1282`).

[`Config.ValidateStation`](https://pkg.go.dev/github.com/user00265/go-gabbi#Config.ValidateStation)
checks the form. Whether a well-formed grid fits the station is for you to decide.

## Credentials

TrustedQSL's application builds the certificate list with `tqsl_selectCertificates`, which
leaves out expired and superseded certificates unless asked for them
(`apps/tqsl.cpp:765-774`, `src/openssl_cert.cpp:1128`, `3835-3849`). Run from the command
line, it exits with status 4 before reading the log when none matches the station's
callsign and DXCC entity (`apps/tqsl.cpp:2165`, `2227-2236`, `apps/tqslapp.h:82`).
`SignLogFile` takes a `logverify` argument that defaults to -1, meaning "not on command
line", and with -1 it jumps past that check (`apps/tqslapp.h:149`,
`apps/tqsl.cpp:2125-2139`, `2249`). The converter then picks the first certificate whose
callsign, DXCC entity and QSO date range match the QSO (`src/tqslconvert.cpp:571-599`).

TrustedQSL checks a certificate's chain when it imports the certificate, against the roots
it has stored, and accepts expired certificates there
(`src/openssl_cert.cpp:4484`, `4535`, `4336-4341`). `src/tqslconvert.cpp` has no call to a
verify function.

[`Sign`](https://pkg.go.dev/github.com/user00265/go-gabbi#Sign) takes the first credential in
your list that matches, after leaving out expired and superseded ones, so the order of your
list is a decision. No function except
[`VerifyChain`](https://pkg.go.dev/github.com/user00265/go-gabbi#VerifyChain) checks a chain,
and it checks only against roots you pass. See
[Certificates and chain verification](https://github.com/user00265/go-gabbi/wiki/Certificates-and-chain-verification).

## Signing output

The application writes the output file as it goes. When no QSO was signed it deletes the
file (`apps/tqsl.cpp:2730-2748`). In test-signing mode it rolls the duplicate database back
instead of committing (`apps/tqsl.cpp:2776-2780`).

`Sign` streams to your writer. When `Report.Commit` is false, discard what was written and
roll the duplicate store back. See
[Signing and duplicates](https://github.com/user00265/go-gabbi/wiki/Signing-and-duplicates).

## Duplicate store

TrustedQSL keeps a SQLite table `QSOs(tContact, QTH)` in `uploaded.db`
(`src/tqslconvert.cpp:780-782`), and starts a transaction when it opens the file
(`src/tqslconvert.cpp:886-887`), which it does unless duplicates are allowed
(`src/tqslconvert.cpp:1200-1201`). It ends the transaction with `tqsl_converterCommit` or
`tqsl_converterRollBack` (`src/tqslconvert.cpp:2082-2110`). For `-a all` it throws the first
pass away and signs again with duplicates allowed (`apps/tqsl.cpp:2616-2619`,
`2712-2727`).

You implement
[`DupeStore`](https://pkg.go.dev/github.com/user00265/go-gabbi#DupeStore), open a transaction
before `Sign`, commit it only when `Report.Commit` is true, and after
[`ErrRestart`](https://pkg.go.dev/github.com/user00265/go-gabbi#pkg-variables) call `Sign`
again with the same input, so the input must be replayable.

## Certificate requests

The request wizard makes checks before it builds a request, and `tqsl_createCertRequest`
makes none of them. They are the renewal window, the 1x1 and portable callsign rules, and
overlapping certificates and pending requests (`apps/crqwiz.cpp:1576-1608`, `1613-1714`,
`1859-1875`, `apps/tqsl.cpp:7501-7514`). `tqsl_createCertRequest` also writes the new private key to
TrustedQSL's own key store (`src/openssl_cert.cpp:728-796`).

[`BuildRequest`](https://pkg.go.dev/github.com/user00265/go-gabbi#BuildRequest) returns the
key and submits nothing. Keep the key until the certificate arrives, then pass both to
[`Pair`](https://pkg.go.dev/github.com/user00265/go-gabbi#Pair). Run the checks yourself.
[Certificate requests and renewal](https://github.com/user00265/go-gabbi/wiki/Certificate-requests-and-renewal)
has the list.

## Renewal warning

Requesting a renewal before the certificate expires invalidates it at once. The sentence
reads the same in TrustedQSL's help page (`apps/help/tqslapp/renewing.htm:16`) and in
[`RenewalWarning`](https://pkg.go.dev/github.com/user00265/go-gabbi#RenewalWarning). Show it
before you submit a renewal. This block takes a credential `cred` loaded earlier.

```go
if !cred.Cert.Renewable(time.Now(), gabbi.DefaultRenewalWindow) {
        return errors.New("outside the renewal window")
}
fmt.Println(gabbi.RenewalWarning)
return nil
```

## Network

TrustedQSL's application uses libcurl. A process-wide flag, `verifyCA`, is cleared after a
verification failure in five places, and four kinds of request read it, so later uploads,
status lookups, clock checks and version checks in that run go unverified
(`apps/tqsl.cpp:165`, `3309-3312`, `3974-3976`; the Network page has the full list).
The `service` subpackage uses the `*http.Client` you give it and never retries, so TLS policy,
proxies, redirects, timeouts and rate limiting are yours. A `ReportQuery` holds the account
password, and `Client.Confirmations` puts it in the request URL. Do not log a `ReportQuery`
through a struct field or an encoder, and do not use a `RoundTripper` that logs URLs.
See [Network service](https://github.com/user00265/go-gabbi/wiki/Network-service).