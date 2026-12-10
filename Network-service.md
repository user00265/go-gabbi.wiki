# Network service

The optional `service` subpackage talks to ARRL's Logbook of the World over HTTP. TrustedQSL's
application does the same work with libcurl, reads its URLs and patterns from its settings
(`apps/tqsl.cpp:3100-3104`) and keeps a process-wide flag for TLS verification
(`apps/tqsl.cpp:165`). This page compares the
two and shows the calls. The root package never touches the network. See
[Library and application boundary](https://github.com/user00265/go-gabbi/wiki/Library-and-application-boundary)
for the overview.

## What TrustedQSL's application does

`tqsl_curl_init` sets up every transfer. It follows redirects, sends a browser-style
`User-Agent` "for picky firewalls", and reads proxy host, port and type from the settings
(`apps/tqsl.cpp:3049-3057`, `3059-3087`). It never sets `CURLOPT_SSL_VERIFYPEER`
(`apps/tqsl.cpp:3021-3087`), so a request on a fresh handle that does not set it is
verified by libcurl's default. The update download can reuse an existing handle and then
keeps that handle's setting (`apps/tqsl.cpp:3835-3836`).

The flag `verifyCA` is a process-wide static, true at the start (`apps/tqsl.cpp:165`). Four
requests pass it to `CURLOPT_SSL_VERIFYPEER`:

- the upload (`apps/tqsl.cpp:3160`);
- the certificate status lookup (`apps/tqsl.cpp:3947`);
- the clock check, `DoCheckClock` (`apps/tqsl.cpp:4284`, `4310`);
- the version check (`apps/tqsl.cpp:4431`).

Five places clear it after a verification failure: the upload (`apps/tqsl.cpp:3309-3312`), the
configuration file download (`apps/tqsl.cpp:3797-3800`), the program update download
(`apps/tqsl.cpp:3890-3893`), the status lookup (`apps/tqsl.cpp:3974-3976`) and the version check
(`apps/tqsl.cpp:4555-4558`). After a failure in any of them, later uploads, status lookups,
clock checks and version checks in that run are unverified. The upload, the configuration
download, the update download and the version check retry at once. The configuration and update
downloads do not set the option themselves, and the configuration download starts each try
with a new handle from `tqsl_curl_init` (`apps/tqsl.cpp:3745`), so its retry does not read the
flag. The status lookup does not
retry. The LoTW sync builds its handle with `tqsl_curl_init` and does not read the flag
(`apps/tqsl.cpp:4674`). A failed proxy lookup also makes the upload retry without a proxy
(`apps/tqsl.cpp:3314-3320`).

| Operation | TrustedQSL | Source |
|---|---|---|
| Upload a log or a request | multipart `POST` to `https://lotw.arrl.org/lotw/upload`, field `upfile`; the reply is read for the markers `<!-- .UPL. ... -->` and `<!-- .UPLMESSAGE. ... -->` | `apps/tqsl_prefs.h:69-74`, `apps/tqsl.cpp:3090-3300` |
| Certificate status | `GET https://lotw.arrl.org/lotw/crl?serial=<n>`; the status is the text inside `<Status>` | `apps/tqsl_prefs.h:80-81`, `apps/tqsl.cpp:3927-3977` |
| Confirmations | `GET https://lotw.arrl.org/lotwuser/lotwreport.adi` with the login and password in the query | `apps/tqsl.cpp:4626-4778` |
| User activity | none. Nothing in the 2.8.8 source mentions the file | |

### Upload

`UploadFile` takes the URL, the field name, the two regular expressions and the word that
means success from the settings, with defaults in `apps/tqsl_prefs.h:69-74`
(`apps/tqsl.cpp:3100-3104`). It names a log `<TQSLUpl YYYYMMDD-HHMM> name.tq8` and sends a
request by its path (`apps/tqsl.cpp:2965`, `7410`), as `application/octet-stream`
(`apps/tqsl.cpp:3187-3190`).

It does not set `CURLOPT_FAILONERROR` for the upload, so the HTTP status is not looked at.
It accepts the upload when the text after `.UPL.` is `accepted` (`apps/tqsl.cpp:3254-3256`).
For a request it also treats a message that contains `Started processing` and then `Your
certificate request contains error` as a rejection (`apps/tqsl.cpp:3252`, `3266-3274`). A
reply with no marker is reported as an unexpected response, and a marker that says anything but
`accepted` is a rejection (`apps/tqsl.cpp:3291-3305`).

When the upload is part of signing, the application commits the duplicate database only
after the upload succeeds, and rolls it back otherwise (`apps/tqsl.cpp:2974-2992`).

### Certificate status

The application sends the serial of each certificate of a callsign and reads the word
between `<Status>` tags. `Bad serial`, `Superceded` and `Expired` each block the station
location with a message. `Unrevoked` clears it, and any other word counts as "can't tell",
which also clears it (`apps/tqsl.cpp:3405-3425`). A failed lookup leaves the result at
`Unknown` (`apps/tqsl.cpp:3958`).

### Confirmations

`DoLoTWSync` allows one run a day (`apps/tqsl.cpp:4628-4637`), asks for the account's username
and password (`apps/tqsl.cpp:4653-4666`) and builds a URL with both in the query string
(`apps/tqsl.cpp:4669-4672`). It saves the reply to `lotwqsos.adif` in TrustedQSL's base
directory (`apps/tqsl.cpp:4685`). A reply that starts with `<` is an HTML page, and the
application looks in it for a line that starts with `<I>` and shows that as the login error
(`apps/tqsl.cpp:4732-4748`). On success it wipes the duplicate database and fills it from the
downloaded QSOs (`apps/tqsl.cpp:4753-4765`).

## With go-gabbi

[`service.Client`](https://pkg.go.dev/github.com/user00265/go-gabbi/service#Client) has three
fields: `HTTP`, your `*http.Client`; `BaseURL`, which defaults to `https://lotw.arrl.org`; and
`UserAgent`, which defaults to `go-gabbi`. A client without `HTTP` returns `ErrNoClient`.
The package never constructs an `*http.Client`.

| TrustedQSL | go-gabbi |
|---|---|
| libcurl settings, proxy, timeouts | your `http.Client` and `http.RoundTripper` |
| retry, proxy fallback | none. The package never retries. Add retries in your transport |
| `verifyCA` set to false | never. The package never turns verification off. Your `http.Client` sets TLS policy |
| `UploadFile` | [`Client.Upload`](https://pkg.go.dev/github.com/user00265/go-gabbi/service#Client.Upload) |
| `tqsl_checkCertStatus` | [`Client.CertStatus`](https://pkg.go.dev/github.com/user00265/go-gabbi/service#Client.CertStatus) |
| `DoLoTWSync` download | [`Client.Confirmations`](https://pkg.go.dev/github.com/user00265/go-gabbi/service#Client.Confirmations) |
| none | [`Client.UserActivity`](https://pkg.go.dev/github.com/user00265/go-gabbi/service#Client.UserActivity) |

Your transport owns retries, rate limiting and logging. The package keeps no state between
calls.

### Upload

`Upload` takes the file as an `io.Reader`, the file name for the multipart part, and an
[`UploadKind`](https://pkg.go.dev/github.com/user00265/go-gabbi/service#UploadKind):

| Kind | Carries | Reply check |
|---|---|---|
| `LogUpload` | a signed `.tq8` | `.UPL.` must say `accepted` |
| `RequestUpload` | a `.tq5` request | the same, and a message that reports a request error is a rejection |

Any other kind returns `ErrInvalidUpload` before a request is made. The body is sent in chunks,
since its length is unknown. A reply over 1 MiB is an `ErrUnexpectedResponse`, a limit that
TrustedQSL does not have. The HTTP status is ignored, as in TrustedQSL. A refusal arrives as
a `*RejectedError`, which wraps `ErrRejected` and carries the service's message. The file name
goes into the part as you give it, so build the `<TQSLUpl ...>` name yourself if you want it.

You supply `client`, a `service.Client` with your `*http.Client`, and `tq8`, the gzipped
file.

```go
result, err := client.Upload(ctx, bytes.NewReader(tq8), "log.tq8", service.LogUpload)
var rejected *service.RejectedError
switch {
case errors.As(err, &rejected):
        return "", fmt.Errorf("the service refused the log: %s", rejected.Message)
case err != nil:
        return "", err
}
return result.Message, nil
```

An ordinary `io.Reader` cannot be interrupted while a `Read` blocks. A reader that implements
`service.ContextReader` can. The `Upload` documentation has the details.

TrustedQSL has two orders for the duplicate database. Signing to a file commits when the run
ends (`apps/tqsl.cpp:2776-2780`). Signing and uploading in one step commits only after the upload
succeeds and rolls back otherwise (`apps/tqsl.cpp:2974-2992`). For the second order, call the
loop in [Signing and duplicates](https://github.com/user00265/go-gabbi/wiki/Signing-and-duplicates)
with `commit` set to false. It returns the `.tq8` bytes and the open transaction. This block takes
both. On every path the transaction ends here: a failed upload rolls it back, and a successful
one commits it. If the commit itself fails after the service accepted the file, the store lacks
those QSOs and the next run signs them again.

```go
result, err := client.Upload(ctx, bytes.NewReader(tq8), "log.tq8", service.LogUpload)
if err != nil {
        tx.Rollback()
        return "", err
}
return result.Message, tx.Commit()
```

### Certificate status

`CertStatus` takes the certificate's serial and returns one of `Unrevoked`, `Superseded`,
`Expired` or `BadSerial`. A status of 400 or above is an `ErrUnexpectedResponse`, as with
`CURLOPT_FAILONERROR` in TrustedQSL (`apps/tqsl.cpp:3952`). A word it does not know is an
`ErrUnexpectedResponse` as well, where TrustedQSL goes on as if the certificate were
good (`apps/tqsl.cpp:3421-3424`). Every error returns the zero `CertStatus`, so a failed
lookup cannot pass for a good certificate. What your application does when the service
cannot be reached is your decision.

```go
status, err := client.CertStatus(ctx, serial)
if err != nil {
        return false, err
}
return status == service.Unrevoked, nil
```

Here `serial` is a `*big.Int` with the certificate's serial number.

### User activity

`UserActivity` fetches `/lotw-user-activity.csv`. With a non-zero `since` it sends
`If-Modified-Since`, and a `304` gives `NotModified`. The reply may be up to 64 MiB.

```go
activity, err := client.UserActivity(ctx, lastFetched)
if err != nil {
        return nil, err
}
if activity.NotModified {
        return nil, nil
}
return activity.Users, nil
```

### Confirmations

`Confirmations` returns the report stream unparsed, as an `io.ReadCloser` that you must close.
It recognizes the report by its header line `ARRL Logbook of the World Status Report`. A
reply with another body is an `ErrBadLogin` for the login failure page, an `ErrRateLimited`
for the request limit page, and an `ErrUnexpectedResponse` otherwise. TrustedQSL tells these
apart differently (`apps/tqsl.cpp:4732-4748`).

Your application fills a `ReportQuery` with the account login and password and the filters.

```go
qslOnly := true
body, err := client.Confirmations(ctx, service.ReportQuery{
        Login:    login,
        Password: password,
        QSLOnly:  &qslOnly,
        QSLSince: since,
})
if err != nil {
        return err
}
defer body.Close()
_, err = io.Copy(dst, body)
return err
```

`dst` is where your application keeps the report. The package returns the ADIF text and does
not parse it, so reading the confirmations into your log is your job. TrustedQSL's own
download also rebuilds its duplicate database from the data it fetches. go-gabbi has no call
for that, and [`DupeKey`](https://pkg.go.dev/github.com/user00265/go-gabbi#DupeKey) and
[`StationDetails`](https://pkg.go.dev/github.com/user00265/go-gabbi#StationDetails) give the key
and value a store would hold.

### Where the password can leak

The service takes the login and password in the URL query, which is how TrustedQSL builds its
URL as well (`apps/tqsl.cpp:4669-4672`). So the password sits in the request URL.

- A `RoundTripper`, proxy or server log that records request URLs records the password. Do not
  use a transport that logs URLs, and keep `BaseURL` on HTTPS.
- Printing a `ReportQuery`, a pointer to one, or a struct that holds one in an exported field,
  slice or map shows `REDACTED` in place of the password. Inside an unexported field of another
  struct, `fmt` prints the fields itself, and an encoder that reads fields by reflection, such
  as `encoding/json`, does the same.
- Errors that `net/http` returns carry the request URL. The errors of this package drop that
  text.
- A redirect policy or transport you install can change the headers of a request. Redirect
  destinations can contain credentials supplied by the server. The `Referer` the package sets
  holds the origin only.

## What your application still does

- Build the `*http.Client`: TLS, proxy, redirects, timeouts, retries and rate limits.
- Name the upload file, and decide when to commit the duplicate store.
- Decide what a status the service did not give, or a network failure, means for signing.
- Keep the account password out of logs and encoded structs.
- Parse the confirmation report and merge it with your log.