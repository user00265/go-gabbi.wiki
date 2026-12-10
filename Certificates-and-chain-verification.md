# Certificates and chain verification

A callsign certificate arrives in one of two files: a `.p12` that TrustedQSL exported (or
that holds a certificate and its key), or a `.tq6` that the service sends back after a
request. This page follows each file through TrustedQSL and shows the go-gabbi calls. See
[Library and application boundary](https://github.com/user00265/go-gabbi/wiki/Library-and-application-boundary)
for the overview.

## What TrustedQSL's application does

`LoadCertWiz` asks for a file and chooses the import by its extension
(`apps/loadcertwiz.cpp:262-317`).

| File | Steps | Source |
|---|---|---|
| `.tq6` | calls `tqsl_importTQSLFile`. On success it removes the callsign from the pending request list, calls the export command for the new certificate, then asks whether to back it up | `apps/loadcertwiz.cpp:276-297`, `189-237` |
| `.p12` | calls `tqsl_importPKCS12File` with an empty passphrase. On a passphrase error it asks the user, tries the passphrase as typed, and then converted to UCS-2 | `apps/loadcertwiz.cpp:298-316`, `344-390` |

A preference makes the application ask for a new passphrase to protect the imported key
(`apps/loadcertwiz.cpp:365-369`). After an import, `cert_cleanup` asks the service for the
certificate's status and stores it. When the status is current or unknown it deletes every
other certificate of that callsign that is superseded or expired
(`apps/tqsl.cpp:7145-7178`).

### The `.p12` import

`tqsl_importPKCS12` (`src/openssl_cert.cpp:2809`) does these things in order:

1. Verifies the file's MAC with the passphrase. A file without a valid MAC fails as a wrong
   passphrase (`2873-2878`).
2. Sorts each certificate. One whose `basicConstraints` marks it a CA is a root when it signs
   itself and an intermediate otherwise. Every other certificate must have an `AROcallsign`
   subject entry (`2934-2959`).
3. Reads the key from a shrouded key bag with its attributes (`2964-3040`). A key in a plain
   key bag is refused (`3104-3107`).
4. Writes the key back out, encrypted with triple DES when there is a passphrase
   (`3073-3083`), to TrustedQSL's key store (`3147-3160`).
5. Imports the roots, then the intermediates, then the callsign certificates
   (`3161-3179`).

### The `.tq6` import

`tqsl_importTQSLFile` first imports TrustedQSL's two built-in root and CA certificates as
trusted (`src/location.cpp:4279-4282`). It then imports each `rootcert`, `cacert` and
`usercert` element of the file, in that order (`src/location.cpp:4308-4336`). A
`tqslconfig` element is written to `config.xml` unless the installed configuration is as new
or newer (`src/location.cpp:4344-4406`).

### What every certificate goes through

`tqsl_import_cert` reads one PEM certificate (`src/openssl_cert.cpp:424-430`) and hands it to
a handler by type:

| Type | Check | Source |
|---|---|---|
| root | a verify call whose callback accepts a depth-zero self-signed, untrusted or expired certificate | `src/openssl_cert.cpp:4451-4461`, `4322-4333` |
| intermediate | verified against the stored roots, expired accepted | `src/openssl_cert.cpp:4471-4493`, `4336-4341` |
| callsign | a stored key with the same public key must exist, then the chain is verified against the stored roots and intermediates, expired accepted | `src/openssl_cert.cpp:4511`, `4519-4544`, `4336-4341` |

The store then refuses a certificate whose issuer and serial it already holds, and a callsign
certificate that expires before another one stored for the same callsign
(`src/openssl_cert.cpp:4639-4675`). A certificate that is not yet valid fails verification with
a message about the computer's date (`src/openssl_cert.cpp:4050-4052`).

Exporting a `.p12` verifies the chain the same way, expired accepted, and puts the
certificate and its chain in the file (`src/openssl_cert.cpp:2562-2591`, `2611-2630`). The
converter that signs a log never verifies a chain: `src/tqslconvert.cpp` contains no call to
the verify function.

## With go-gabbi

| TrustedQSL | go-gabbi |
|---|---|
| `tqsl_importPKCS12` | [`LoadPKCS12`](https://pkg.go.dev/github.com/user00265/go-gabbi#LoadPKCS12), which returns a `Credential` and the other certificates in the file |
| `tqsl_importTQSLFile` | [`ParseTQ6`](https://pkg.go.dev/github.com/user00265/go-gabbi#ParseTQ6), which returns `Roots`, `CAs`, `Users` and `Config` |
| matching a certificate to a stored key | [`Pair`](https://pkg.go.dev/github.com/user00265/go-gabbi#Pair) |
| a certificate and a key from your own storage | [`ParseCertificate`](https://pkg.go.dev/github.com/user00265/go-gabbi#ParseCertificate) and [`NewCredential`](https://pkg.go.dev/github.com/user00265/go-gabbi#NewCredential) |
| `tqsl_exportPKCS12` | [`ExportPKCS12`](https://pkg.go.dev/github.com/user00265/go-gabbi#ExportPKCS12) |
| `tqsl_ssl_verify_cert` | [`VerifyChain`](https://pkg.go.dev/github.com/user00265/go-gabbi#VerifyChain) with [`VerifyOptions`](https://pkg.go.dev/github.com/user00265/go-gabbi#VerifyOptions) |
| the key store and the certificate store | none. You store them |

`LoadPKCS12` treats a certificate as a CA when its `basicConstraints` says so, and requires an
`AROcallsign` entry on every other certificate, as the import does. It cannot detect a key in
a plain key bag. A file without a MAC gives `ErrUnprotected`, and a wrong passphrase gives
`ErrPassword`. `ExportPKCS12` writes a file that TrustedQSL imports. It has no friendly
name and none of the request attributes that the file TrustedQSL writes carries.

`ParseCertificate` reads the callsign, the DXCC entity, the two QSO dates and the superseded
value from the certificate. `NewCredential` checks that the signer is an RSA key of at most
1024 bits and matches the certificate.

### Chains

No function except `VerifyChain` checks a chain. `ParseTQ6`, `Pair`, `LoadPKCS12` and `Sign`
do not. TrustedQSL checks on import, against roots it holds. go-gabbi holds no roots, so you
pass the ones you trust. The `VerifyChain` documentation lists the SHA-256 fingerprints of the
public ARRL certificates for callers that pin them.

The zero `VerifyOptions` is stricter than TrustedQSL and rejects any expired certificate.
Set both `AllowExpiredCA` and `AllowExpiredLeaf` to match what TrustedQSL accepts on import and
export. That matches TrustedQSL for dates only. Not-yet-valid certificates, bad signatures and
missing issuers fail either way, and Go's verifier also rejects SHA-1-signed certificates. Go's
parser rejects a negative serial number and some names that OpenSSL reads. The `VerifyChain`
documentation lists them. This
matters for ARRL's 2023 Production CA: the `VerifyChain` documentation gives its expiry date,
which can fall before the end of a certificate it issued.

TrustedQSL stores a root that arrives in a `.tq6` after a verify call whose callback
accepts a self-signed, untrusted or expired certificate (`src/openssl_cert.cpp:4451-4461`,
`4322-4333`). `ParseTQ6` returns `Roots` without trusting them, so passing them to
`VerifyChain` as roots would trust whatever the file holds.

This block takes the bytes of a `.p12`, its passphrase and your trusted `roots`. It returns
the credential when the chain verifies.

```go
cred, chain, err := gabbi.LoadPKCS12(p12Bytes, password)
if err != nil {
        return gabbi.Credential{}, err
}
_, err = gabbi.VerifyChain(cred.Cert.X509, chain, roots, gabbi.VerifyOptions{
        AllowExpiredCA:   true,
        AllowExpiredLeaf: true,
})
return cred, err
```

`LoadPKCS12` returns the remaining certificates in file order, which are normally the ARRL
chain, and `VerifyChain` uses them as intermediates.

### When the `.tq6` arrives

Pair the file's callsign certificate with the key you kept from the request, verify the
chain against your roots, and write a `.p12` for backup. `VerifyChain` returns the chain from
the leaf to the root, so the CA certificates are `chain[1:]`. The block takes `tq6Bytes`, the
`key` from `BuildRequest`, and your `roots`.

```go
tq6, err := gabbi.ParseTQ6(bytes.NewReader(tq6Bytes))
if err != nil {
        return nil, err
}
cred, err := gabbi.Pair(tq6.Users, key)
if err != nil {
        return nil, err
}
opt := gabbi.VerifyOptions{AllowExpiredCA: true, AllowExpiredLeaf: true}
chain, err := gabbi.VerifyChain(cred.Cert.X509, tq6.CAs, roots, opt)
if err != nil {
        return nil, err
}
return gabbi.ExportPKCS12(cred, chain[1:], "")
```

## Expiry and QSO dates

A certificate has two date ranges. The X.509 validity says when the certificate itself is
good. The QSO range, in the `QSONotBeforeDate` and `QSONotAfterDate` extensions, says which
QSO dates it may sign.

TrustedQSL's expiry check compares the UTC date of `notAfter` with today's UTC date, and
also treats the service's expired or invalid status as expired
(`src/openssl_cert.cpp:870-903`). The converter picks a certificate whose QSO range holds the
QSO date, inclusive at both ends, and skips one that lacks either date
(`src/tqslconvert.cpp:588-596`).

go-gabbi does the same in [`Sign`](https://pkg.go.dev/github.com/user00265/go-gabbi#Sign).
`SignOptions.Now` is the time of the expiry check, and the `Certificate` fields
`QSONotBefore` and `QSONotAfter` are the QSO range. When no unexpired certificate matches
the callsign and DXCC entity, each QSO fails with `ErrCertMismatch`, which also wraps
`ErrExpired` when only expired certificates matched. A QSO that no matching certificate's
range covers fails with `ErrDateRange`.

## The superseded check

TrustedQSL reads a `supercededCertificate` extension of a stored callsign certificate as the
issuer text and serial of the certificate it replaces, `<issuer>;<serial>`
(`src/openssl_cert.cpp:1038`, `1056`). `tqsl_isCertificateSuperceded` treats a certificate as
superseded when the service's stored status says so, or when another stored callsign
certificate names it in that extension (`src/openssl_cert.cpp:1019`, `1035-1068`). It also
accepts the issuer text with `/Email` read as `/emailAddress` (`src/openssl_cert.cpp:1043-1054`).
`tqsl_selectCertificates` leaves superseded certificates out by default
(`src/openssl_cert.cpp:3844-3849`).

`Certificate.Supersedes` holds the extension. `Sign` leaves out a credential that another
credential in its list supersedes. It sees only the certificates you pass, and it has no
stored status from the service, so a certificate the service has marked superseded still
signs unless you drop it. Order the list you give to `Sign` with that in mind.

## What your application still does

- Store certificates, private keys and the chain, and protect the keys.
- Choose and hold the trusted roots, and call `VerifyChain` when you want a chain check.
- Fetch the service's certificate status, and drop credentials that are superseded or
  revoked. See [Network service](https://github.com/user00265/go-gabbi/wiki/Network-service).
- Order the credentials you pass to `Sign`.
- Offer a backup `.p12` after a `.tq6` import, as TrustedQSL does.