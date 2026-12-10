# Certificate requests and renewal

A callsign certificate comes from a request that the operator submits to the service. LoTW
staff process it, which TrustedQSL tells the user can take several business days, and the
signed certificate arrives by email (`apps/crqwiz.cpp:1666-1669`, `1707-1709`).
TrustedQSL's application walks the user through a wizard and calls
`tqsl_createCertRequest`. go-gabbi has `BuildRequest` for that call, and leaves the
wizard's checks to your application. See [Library and application
boundary](https://github.com/user00265/go-gabbi/wiki/Library-and-application-boundary) for
the overview.

## What TrustedQSL's application does

The request wizard chains its pages in `CRQWiz::CRQWiz` (`apps/crqwiz.cpp:245-252`). The
provider page is skipped when TrustedQSL knows exactly one certificate provider. The
signing page appears only when no certificate was handed to the wizard.

| Page | Asks | Source |
|---|---|---|
| Provider | the certificate provider. Nothing to validate | `apps/crqwiz.cpp:1206-1209` |
| Callsign | callsign, DXCC entity, first and last QSO date | `apps/crqwiz.cpp:1245-1724`, `1727-1898` |
| Type | what the certificate is for: a replacement of a former call, a QSL manager, a club, a DXpedition, a special event, or none of these | `apps/crqwiz.cpp:1049-1091` |
| Name | name, address, city, state, postal code, country | `apps/crqwiz.cpp:1909-1997` |
| Email | email address | `apps/crqwiz.cpp:2000-2033` |
| Passphrase | an optional passphrase for the private key, entered twice | `apps/crqwiz.cpp:952-1047`, `2036-2064` |
| Signing | the certificate that signs the request, when one is required | `apps/crqwiz.cpp:2079-2133` |

After the callsign page the wizard goes straight to the name page for a renewal, for entity
NONE, for a 1x1 callsign, for a portable callsign, and when TrustedQSL holds no certificate to
sign with. Otherwise it asks for the type (`apps/crqwiz.cpp:598-625`).

### Checks before a request

The callsign page makes most of the checks. Most end the page with a message. The slash rule
and the DXCC narrowing shape the form instead. None of them reaches the library.

| Check | Source |
|---|---|
| the callsign is at most `TQSL_CALLSIGN_MAX` characters | `apps/crqwiz.cpp:1276-1281` |
| a slash makes it a portable callsign, split into a home call and a modifier | `apps/crqwiz.cpp:1283-1345` |
| the DXCC list is narrowed by the callsign's prefix unless the user asks for all entities | `apps/crqwiz.cpp:1406-1427` |
| an entity is selected | `apps/crqwiz.cpp:1484-1487` |
| the start date is valid, the end date is valid or blank, and the end is not before the start | `apps/crqwiz.cpp:1517-1529` |
| both dates fall within the entity's first and last valid dates; a blank end becomes the entity's end date | `apps/crqwiz.cpp:1539-1573` |
| a three-character US callsign (a 1x1) starts with W, K or N, has a digit second and a letter other than X last | `apps/crqwiz.cpp:1584-1604` |
| a 1x1 request has an end date | `apps/crqwiz.cpp:1607-1610` |
| a new request does not overlap the QSO dates of a certificate for the same callsign and entity | `apps/crqwiz.cpp:1624-1656` |
| no request for the callsign is pending, and no more than three in the past 24 hours | `apps/crqwiz.cpp:1661-1714` |
| a US callsign that the FCC ULS lookup does not find is refused, in this case only: the lookup runs, it returned "not found", a lookup of `W1AW` finds something, and the request has no end date. An error reading the ULS data, or a network error, lets the call through. With an end date the call counts as a former call and needs a valid certificate to sign the request | `apps/crqwiz.cpp:1740-1753`, `1797-1819` |
| entity NONE, a 1x1 callsign and a portable callsign need a valid certificate to sign with | `apps/crqwiz.cpp:1841-1876` |
| a QSO end date draws a warning that the user must confirm | `apps/crqwiz.cpp:1878-1894` |

The ULS lookup runs only when no message is set yet, the entity is a US one, the call is not a
1x1 and has the shape of a US callsign (`apps/crqwiz.cpp:1740`). A found call fills the next page
with a name and address (`apps/crqwiz.cpp:1754-1795`).

The name page requires a name, an address line and a city (`apps/crqwiz.cpp:1918-1924`). The
email page requires an `@` that is not first, and a `.` that is at least two characters after
it and not last (`apps/crqwiz.cpp:2008-2011`). The passphrase page requires the two entries to match
(`apps/crqwiz.cpp:2045-2046`). The name, address and email are kept in TrustedQSL's settings
for the next request (`apps/crqwiz.cpp:1988-1995`, `2030-2031`).

### Renewal

TrustedQSL enables the Renew command only for a certificate that `tqsl_isCertificateRenewable`
accepts, with the window from the `RenewalWindow` setting, 180 days by default
(`apps/tqsl.cpp:7501-7514`, `7552-7554`, `apps/util.h:27`). Its expiry check also offers a
renewal when a certificate is about to expire (`apps/tqsl.cpp:4175-4185`).

`CRQWizardRenew` fills the request from the certificate: provider, callsign, name, DXCC
entity, QSO dates, email address, and the address stored with the key (`apps/tqsl.cpp:7192-7245`).
The certificate being renewed signs the request (`apps/tqsl.cpp:7326`). The request type is
`TQSL_CRQ_RENEWAL` when `renew` is set and `TQSL_CRQ_ADDITIONAL` when it is not
(`src/openssl_cert.cpp:624`).

                                                                                                                                                                                                                          Requesting a renewal before the certificate expires invalidates it at once. TrustedQSL's help
page says so (`apps/help/tqslapp/renewing.htm:16`), and
[`RenewalWarning`](https://pkg.go.dev/github.com/user00265/go-gabbi#RenewalWarning) carries the
same sentence.

### After the wizard

For a finished wizard `MyFrame::CRQWizard` builds a `TQSL_CERT_REQ` from the entries and, if a
signer is set, unlocks the signer's key with a passphrase prompt (`apps/tqsl.cpp:7306-7354`).
It asks whether to upload the request now, and that answer picks the path: a yes uses a file
under TrustedQSL's base directory, and a no asks where to save it (`apps/tqsl.cpp:7355-7383`).
It then calls `tqsl_createCertRequest` (`apps/tqsl.cpp:7385`) and, after a yes, uploads the
file (`apps/tqsl.cpp:7397-7410`).

On success the application records the callsign under the `RequestPending` setting and a time
stamp under `RequestRecord`, the two lists the callsign page reads for its pending checks
(`apps/tqsl.cpp:7452-7467`). On failure or cancel `deleteRequest` removes the stored key of the
request (`apps/tqsl.cpp:7253-7272`, `7339`, `7394`).

## What `tqsl_createCertRequest` does

`tqsl_createCertRequest` (`src/openssl_cert.cpp:497`) works in this order:

1. Requires a signer, when one is given, to hold a private key (`523-528`).
2. Trims the text and requires a name, callsign, address line, city, country and email
   address (`536-570`, `3761-3770`), an `@` and a `.` after it in the email address (`571-576`),
   a valid start date and an end date that is valid and not earlier (`577-596`).
3. Writes the `.tq5` text: the ident, the request type, the provider, the address fields, the
   entity and the dates (`616-649`).
4. Generates an RSA key of 1024 bits and a certificate request signed with SHA-256, with the
   callsign, name and email in the subject (`653-696`).
5. For a signed request, adds the signature, the signer's issuer and the signer's serial
   (`698-713`).
6. Writes the key, with the request fields, to TrustedQSL's key store (`728-796`). A
   passphrase protects it with triple DES (`781-791`).

The library function does not run the wizard's checks. Those are the table above.

## With go-gabbi

[`BuildRequest`](https://pkg.go.dev/github.com/user00265/go-gabbi#BuildRequest) takes a
[`Request`](https://pkg.go.dev/github.com/user00265/go-gabbi#Request), writes the same `.tq5`
and returns the new key. It stores nothing and submits nothing.

| TrustedQSL | go-gabbi |
|---|---|
| new, renewal or additional by `renew` and `signer` | `Request.Kind`: `NewRequest`, `Renewal`, `Additional`, with `Request.Signer` |
| renewal date test | [`Certificate.Renewable`](https://pkg.go.dev/github.com/user00265/go-gabbi#Certificate.Renewable) and [`DefaultRenewalWindow`](https://pkg.go.dev/github.com/user00265/go-gabbi#pkg-constants) |
| key written to the key store | returned as `*rsa.PrivateKey`. You keep it |
| key passphrase | none. Protect the key as your application protects other secrets |
| `RequestPending` and `RequestRecord` | none. Track your own pending requests |
| upload prompt and `UploadFile` | [`service.Client.Upload`](https://pkg.go.dev/github.com/user00265/go-gabbi/service#Client.Upload) with `RequestUpload`. See [Network service](https://github.com/user00265/go-gabbi/wiki/Network-service) |
| `.tq6` arrives by email | [`ParseTQ6`](https://pkg.go.dev/github.com/user00265/go-gabbi#ParseTQ6), then [`Pair`](https://pkg.go.dev/github.com/user00265/go-gabbi#Pair) |

You supply `cfg`, a parsed configuration. The key is yours to keep until the certificate
arrives.

```go
req := gabbi.Request{
        Kind:         gabbi.NewRequest,
        Callsign:     "KF0TST",
        Name:         "Example Operator",
        Email:        "operator@example.org",
        Address1:     "1 Main Street",
        City:         "Newington",
        State:        "CT",
        Postal:       "06111",
        Country:      "USA",
        DXCC:         291,
        QSONotBefore: gabbi.Date{Year: 2020, Month: time.May, Day: 14},
}
return gabbi.BuildRequest(cfg, req, gabbi.Ident{Program: "MyLogger", Version: "1.0"}, rand.Reader)
```

An open `QSONotAfter` leaves the end of the range open, and becomes the entity's end date when
the entity has one. `BuildRequest` returns an error that wraps `ErrInvalidRequest` for a
field it refuses, and wraps `ErrInvalidIdent` too when the ident is the problem.

### The checks your application makes

`BuildRequest` checks the field sizes of TrustedQSL's request structure and some of the
wizard's checks, such as the email form, the DXCC validity dates and entity NONE needing a
signer. It adds its own, such as a renewal's callsign matching its signer's. Its documentation
lists them. It does not make these wizard checks, and your application does:

- the renewal window, with `Certificate.Renewable`;
- the stored status and supersession of the old certificate, which `Renewable` cannot see;
- a signer for a US 1x1 callsign and for a portable callsign, and an end date for a 1x1
  callsign (`apps/crqwiz.cpp:1576-1608`, `1859-1875`);
- overlapping certificates and pending requests (`apps/crqwiz.cpp:1613-1714`).

`Renewable` is the date test of `tqsl_isCertificateRenewable`: not yet expired, or fewer than
`window` days past expiry, counted in UTC calendar days (`src/openssl_cert.cpp:932-936`,
`977-982`). TrustedQSL's function also never renews a superseded certificate and consults a
stored status and a key-only flag (`src/openssl_cert.cpp:927-930`, `939-952`). Your
application has to apply those from what it knows of the certificate.

A renewal requested before the old certificate expires invalidates it at once
(`apps/help/tqslapp/renewing.htm:16`). Show the warning and wait for the user's
answer before you submit anything.

This block takes a loaded credential `cred` and a `Request` with the address fields filled in.

```go
if !cred.Cert.Renewable(time.Now(), gabbi.DefaultRenewalWindow) {
        return nil, nil, errors.New("outside the renewal window")
}
fmt.Println(gabbi.RenewalWarning)
req.Kind = gabbi.Renewal
req.Signer = &cred
req.Callsign = cred.Cert.Callsign
return gabbi.BuildRequest(cfg, req, gabbi.Ident{Program: "MyLogger", Version: "1.0"}, rand.Reader)
```

### When the certificate arrives

The `.tq6` that comes back holds the signed certificate and the CA chain. TrustedQSL finds the
stored key whose public key matches the certificate, checks the chain, and stores the pair
(`src/openssl_cert.cpp:4511`, `4535-4544`). `Pair` makes the same match on the public key and
returns a `Credential`. `ParseTQ6` verifies nothing, so run
[`VerifyChain`](https://pkg.go.dev/github.com/user00265/go-gabbi#VerifyChain) yourself if you
want the check. See
[Certificates and chain verification](https://github.com/user00265/go-gabbi/wiki/Certificates-and-chain-verification).

```go
tq6, err := gabbi.ParseTQ6(bytes.NewReader(tq6Bytes))
if err != nil {
        return gabbi.Credential{}, err
}
return gabbi.Pair(tq6.Users, key)
```

Here `tq6Bytes` is the file as received and `key` is the key `BuildRequest` returned.

## What your application still does

- Collect the fields the wizard collects, and run its checks.
- Keep the private key, and the request's other details, from the request to the certificate.
- Warn before a renewal, and let the user back out.
- Submit the `.tq5`, or hand it to the user to submit.
- Remember pending requests, so that a user does not request twice.
- Match the arriving `.tq6` to the right key and store the resulting credential.