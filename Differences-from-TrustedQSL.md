# Differences from TrustedQSL

go-gabbi follows TrustedQSL 2.8.8, and its tests compare its output with files that
TrustedQSL 2.8.7 and 2.8.8 wrote. This page lists where it differs, in the order and the three
groups of the package documentation. Each item says what TrustedQSL does, what go-gabbi does,
and what that means for your application. The linked API documentation has the finer detail.
For the duties that the library leaves to you, see
[Library and application boundary](https://github.com/user00265/go-gabbi/wiki/Library-and-application-boundary).

Each difference is a choice: refusing an input where TrustedQSL cuts a value, ignores a
failure or has no defined result, giving one defined result, or differing because go-gabbi is a
library or uses Go's own parsers.

## Where TrustedQSL cuts a value, ignores a failure or has no defined result

go-gabbi refuses the input or gives one defined result.

#### The white-space strip

TrustedQSL strips trailing white space from an ADIF value with a loop that starts at
`resdata + strlen(resdata) - 1` (`src/tqslconvert.cpp:962-968`). For an empty value that
address is the byte before the buffer. go-gabbi has no such read
([`Config.NormalizeQSO`](https://pkg.go.dev/github.com/user00265/go-gabbi#Config.NormalizeQSO)).
Nothing changes for your application.

#### NUL bytes

TrustedQSL measures a value with `strlen` and copies it with `strncpy` into fixed arrays
(`src/tqslconvert.cpp:966`, `977-1011`), so text after a NUL byte is lost. go-gabbi rejects a
NUL byte in QSO and station text with `ErrInvalidQSO` or `ErrInvalidStation`
(`NormalizeQSO`,
[`Config.ValidateStation`](https://pkg.go.dev/github.com/user00265/go-gabbi#Config.ValidateStation)).
Remove NUL bytes in your log conversion if you want those QSOs signed.

#### A long `.tq8` ident

TrustedQSL builds the ident in 512-byte buffers and `snprintf` cuts it
(`src/tqslconvert.cpp:901-902`, `914-917`). go-gabbi returns `ErrInvalidIdent` for a record
over 511 bytes ([`Ident`](https://pkg.go.dev/github.com/user00265/go-gabbi#Ident)). Keep
`Program` and `Version` short.

#### A long email address

TrustedQSL's request structure holds 180 bytes (`src/tqsllib.h:55`). It adds the email to the
CSR subject without checking the result (`src/openssl_cert.cpp:675-677`). OpenSSL limits that
entry to 128 bytes, a rule that lives in OpenSSL and not in the TrustedQSL tree, so an email of
129 to 180 bytes gives a request whose CSR has no email. go-gabbi returns an error that wraps
`ErrInvalidRequest`
([`BuildRequest`](https://pkg.go.dev/github.com/user00265/go-gabbi#BuildRequest)). Validate the
length in your form.

#### A signer's serial number

TrustedQSL reads the signer's serial into a C `long`, and `ASN1_INTEGER_get` returns -1 when it
does not fit (`src/openssl_cert.cpp:711`, `1062-1066`). go-gabbi writes the serial in full, and
the superseded check in `Sign` compares it in full (`BuildRequest`,
[`Sign`](https://pkg.go.dev/github.com/user00265/go-gabbi#Sign)). A request for such a signer
differs from what TrustedQSL writes. Nothing else changes for you.

#### A date part outside 32 bits

`tqsl_initDate` reads each part with `strtol` into an `int` (`src/tqsllib.cpp:967-974`,
`src/tqsllib.h:94-98`), which keeps the low 32 bits. go-gabbi refuses such a certificate at
load, with an error that wraps `ErrNoCertificate`
([`ParseCertificate`](https://pkg.go.dev/github.com/user00265/go-gabbi#ParseCertificate)).

#### A duplicate key past the buffer

TrustedQSL puts the station details in a 128-byte buffer, the duplicate key in another, and the
legacy key in a 1024-byte buffer (`src/tqslconvert.cpp:1194`, `1825-1839`). Its behavior past
those sizes is undefined. go-gabbi cuts at 127 or 1023 bytes
([`DupeKey`](https://pkg.go.dev/github.com/user00265/go-gabbi#DupeKey),
[`StationDetails`](https://pkg.go.dev/github.com/user00265/go-gabbi#StationDetails),
[`LegacyDupeKey`](https://pkg.go.dev/github.com/user00265/go-gabbi#LegacyDupeKey)). A valid
station with a long county and park list can exceed the limit.

#### A long grid list

The grid field's length comes from the configuration (`src/location.cpp:2199`), and
`tqsl_setLocationFieldCharData` cuts a longer value without an error
(`src/location.cpp:2718`). `tqsl_verifyGridFormat` cuts a token to 12 characters, or 6 in
a list (`src/location.cpp:637-638`), and the wizard stores the cut text
(`apps/tqslwiz.cpp:1058-1061`). go-gabbi returns an error in both cases
(`ValidateStation`). Show your user the limit. See
[Stations](https://github.com/user00265/go-gabbi/wiki/Stations).

#### The duplicate store

TrustedQSL's delete statement is `DELETE QSOs WHERE tContact = ?;`, which is not valid
SQL, and its callers ignore the result (`src/tqslconvert.cpp:513`, `1853`, `1941`). Its
insert is `INSERT OR IGNORE` (`src/tqslconvert.cpp:484`), so a row is never replaced.
Under `compliant` and `all` in batch mode the application goes on after a database error
(`apps/tqsl.cpp:2455-2457`, `2491-2494`, `2523-2524`). Interactively, when the Ignore
dialog shows, a database error cancels the run (`apps/tqsl.cpp:2508-2510`). `Sign` deletes
and replaces rows, and a store error stops the run under every action
([`DupeStore`](https://pkg.go.dev/github.com/user00265/go-gabbi#DupeStore), `Sign`). A
store you share with TrustedQSL's `uploaded.db` sees the difference. See [Signing and
duplicates](https://github.com/user00265/go-gabbi/wiki/Signing-and-duplicates).

#### High bytes at the end of a PEM line

TrustedQSL reads PEM with OpenSSL (`src/openssl_cert.cpp:424`). OpenSSL's reader strips
trailing bytes that compare at most a space as `char`, which includes every byte from 0x80
where `char` is signed and none where it is unsigned. That code is part of OpenSSL.
go-gabbi keeps such a byte, as an unsigned build does, so the line fails to
decode ([`ParseTQ6`](https://pkg.go.dev/github.com/user00265/go-gabbi#ParseTQ6)). A `.tq6` with
such a byte can load in one TrustedQSL build and not in another.

#### Attribute names in an issuer

TrustedQSL registers its own objects, such as `AROcallsign`, when it starts
(`src/tqsllib.cpp:80-95`, `357-363`), and it writes the signer's issuer with
`X509_NAME_oneline` (`src/openssl_cert.cpp:709`, `1057`, `1882`). That function prints the
attribute names of the OpenSSL that TrustedQSL is linked with. go-gabbi writes the short names
of OpenSSL 3.6.5 and of the objects TrustedQSL registers, and a dotted OID for a type with no
name. A TrustedQSL linked with another OpenSSL version can name a type that go-gabbi writes as
an OID, or the reverse. That text reaches the issuer in a signed request and in the superseded
check ([`BuildRequest`](https://pkg.go.dev/github.com/user00265/go-gabbi#BuildRequest)).

## Where go-gabbi chooses differently

#### Blank and absent fields

A `QSO` holds values, so a value that trims to empty is absent. TrustedQSL marks a field set
whenever it is present, blank or not (`src/tqslconvert.cpp:977-987`). A blank MODE with a
SUBMODE is mapped by its SUBMODE there (`src/tqslconvert.cpp:984-987`, `1409-1429`), and an
absent MODE is rejected (`src/tqslconvert.cpp:1355-1360`). go-gabbi rejects the blank MODE. A
blank BAND with a blank FREQ passes the required-field check in TrustedQSL and fails later with
`Invalid BAND ()` (`src/tqslconvert.cpp:981-992`, `1438-1443`). go-gabbi rejects it with a
different message. Fill MODE yourself when you have only a submode.

#### A FREQ that is not an ADIF Number

TrustedQSL infers a missing band from the raw text with `atof` (`src/tqslconvert.cpp:1233-1234`),
fails with `Invalid BAND ()` when no band contains the value (`1438-1443`), and clears the
frequency when it disagrees with a given band (`1452-1456`). In the other cases it signs the
text as it is. go-gabbi returns an error for any FREQ that is not an ADIF Number, since the
signed text and what `atof` reads can disagree. Convert frequencies to decimal MHz.

#### ADIF field length limits

TrustedQSL's classic ADIF reader rejects a value longer than the field's limit
(`src/adif.cpp:446-461`), and its ADX reader copies without a check (`src/adif.cpp:348-355`).
go-gabbi applies the classic limits to every `QSO`. Expect an error for a long value from an
ADX source.

#### Station checks beyond the library

TrustedQSL's library does not check a station's callsign, which it takes from a certificate
(`src/location.cpp:1807-1858`), and when it loads a saved location it leaves an unmatched list
value unselected (`src/location.cpp:2943-2957`). Its editor checks IOTA and the grid
(`apps/tqslwiz.cpp:1038-1170`). go-gabbi requires an IOTA of three digits, validates and
uppercases the grid, requires a configured value for a list field, and runs the QSO callsign
check on the station callsign (`ValidateStation`).

#### Request checks

`tqsl_createCertRequest` checks that required text is present, the email shape and the dates
(`src/openssl_cert.cpp:536-596`). The wizard adds more (`apps/crqwiz.cpp:1539-1572`,
`1841-1849`, `2008-2010`). `BuildRequest` checks the field sizes of TrustedQSL's request
structure (`src/tqsllib.h:48-55`) and some of the wizard's checks, such as the email form and
the DXCC validity dates. It adds its own, such as a renewal's callsign matching its signer's.
See [Certificate requests and renewal](https://github.com/user00265/go-gabbi/wiki/Certificate-requests-and-renewal).

#### Unreadable QSO dates and DXCC values

When TrustedQSL cannot read a certificate's DXCC value, its certificate search ends with no
match. When it cannot read a QSO date, it skips that certificate
(`src/tqslconvert.cpp:579-593`). go-gabbi refuses such a certificate at load, and a DXCC value
needs a digit and must not be negative (`ParseCertificate`). You see the error when you load
the certificate, before any QSO is signed.

#### A byte order mark before a PEM block

TrustedQSL reads PEM through OpenSSL (`src/openssl_cert.cpp:424`). OpenSSL strips a UTF-8 byte
order mark at the start of the text and right after the END line of the block before it. That
code is part of OpenSSL. `ParseTQ6` does not strip one, so it finds no certificate behind a
mark. The library's `testdata/pem/openssl.txt` pins both cases.

#### Unreadable CA certificates and version attributes

TrustedQSL skips a root or CA certificate that fails to import
(`src/location.cpp:4314-4316`, `4322-4324`), and reads configuration versions with `strtol`
(`src/location.cpp:492-496`, `4347-4348`). `ParseTQ6` returns an error for a root or CA it
cannot read, and
[`ParseConfig`](https://pkg.go.dev/github.com/user00265/go-gabbi#ParseConfig) rejects a
missing, digitless or overflowing version attribute. A damaged file is never half imported.

#### Chain verification

TrustedQSL accepts an expired certificate at any depth when it imports or exports
(`src/openssl_cert.cpp:4336-4341`). [`VerifyChain`](https://pkg.go.dev/github.com/user00265/go-gabbi#VerifyChain)
rejects expired certificates unless told otherwise.
[`VerifyOptions`](https://pkg.go.dev/github.com/user00265/go-gabbi#VerifyOptions) has the
settings that match TrustedQSL. See
[Certificates and chain verification](https://github.com/user00265/go-gabbi/wiki/Certificates-and-chain-verification).

#### Mode maps and rejected QSOs

TrustedQSL's application drops a custom mode map entry that equals a standard mode, with a
warning (`apps/tqsl.cpp:683-712`).
[`Config.WithModeMap`](https://pkg.go.dev/github.com/user00265/go-gabbi#Config.WithModeMap)
accepts it, so check first if you want TrustedQSL's behavior.

TrustedQSL writes the `tCERT` and `tSTATION` records as soon as its converter returns them,
before it signs the QSO (`src/tqslconvert.cpp:1562-1580`, `apps/tqsl.cpp:2338-2373`), so a
rejected QSO leaves them in the file.
[`Writer.WriteQSO`](https://pkg.go.dev/github.com/user00265/go-gabbi#Writer.WriteQSO) writes
nothing for a rejected QSO. `Sign` leaves them, as TrustedQSL does.

#### The up-front certificate check

Run from the command line, the application exits with status 4 when no unexpired,
unsuperseded certificate fits the station's callsign and DXCC entity
(`apps/tqsl.cpp:2125-2139`, `2165`, `2227-2236`). Called with the default `logverify` of
-1 it skips that check. `Sign` checks every credential's key before it reads a QSO, and
makes no check that some certificate fits the station. Each QSO fails with
`ErrCertMismatch` instead. Run that check yourself when you want to stop early.

#### Input sizes

go-gabbi refuses a configuration or `.tq6` file over 4 MiB or nested over 32 levels. It
refuses an upload or certificate status reply over 1 MiB, and a user activity reply over
64 MiB. TrustedQSL appends a reply to a string with no limit (`apps/tqsl.cpp:1782-1785`).

#### The service package

The package never turns TLS verification off, where TrustedQSL does (`apps/tqsl.cpp:165`,
`3309-3312`, `3974-3976`). It returns an error for a status word it does not know, where
TrustedQSL treats it as "can't tell" and goes on (`apps/tqsl.cpp:3421-3424`). TrustedQSL
sets the status to `Unknown` before it matches the reply and keeps it when the match fails
(`apps/tqsl.cpp:3958-3966`). The library's test data in `service/testdata/uploadresp/`
records the regular-expression engine giving up (`error:-47`, its match limit) on very
long replies, one of them 800 KB, and the README there says `wxRegEx::Matches` reports no
match for that result. `CertStatus` reads the status from such a reply. It recognizes a
confirmation report by its header line, where TrustedQSL looks at whether the reply starts
with `<` (`apps/tqsl.cpp:4732-4748`). See [Network
service](https://github.com/user00265/go-gabbi/wiki/Network-service).

## From being a library, or from the Go libraries it uses

#### Exit statuses

TrustedQSL's command line ends with a status from 0 to 15 (`apps/tqsl.cpp:190-208`,
`apps/tqslapp.h:77-94`). go-gabbi returns errors, and the `Sign` documentation has the table
that maps one to the other. Map the errors to your own exit codes or messages.

#### Certificates you did not pass

TrustedQSL asks its certificate store and the service's stored status
(`src/openssl_cert.cpp:927-952`, `1019`, `1035-1068`). `Certificate.Renewable` and the
superseded check in `Sign` see only the certificates you pass. Apply the stored status
yourself.

#### `.p12` details

TrustedQSL refuses a private key in a plain key bag (`src/openssl_cert.cpp:3104-3107`).
go-gabbi's PKCS#12 reader does not say how a key was stored, so
[`LoadPKCS12`](https://pkg.go.dev/github.com/user00265/go-gabbi#LoadPKCS12) cannot detect it.
TrustedQSL's export adds a friendly name and the request attributes
(`src/openssl_cert.cpp:2626`, `2664-2678`).
[`ExportPKCS12`](https://pkg.go.dev/github.com/user00265/go-gabbi#ExportPKCS12) writes neither,
so for a key imported from such a file TrustedQSL's renewal form gets no address from the
stored key and falls back to the address last saved in its own settings, if any
(`apps/tqsl.cpp:7221-7244`, `src/openssl_cert.cpp:5179-5196`, `apps/crqwiz.cpp:679-682`).

#### Names that Go's parser rejects

TrustedQSL parses certificates with OpenSSL (`src/openssl_cert.cpp:424`, `2909`). Go's parser,
which `VerifyChain` runs on every certificate, rejects some names that OpenSSL reads. The
`VerifyChain` documentation lists them. A chain that TrustedQSL accepts can fail here.

#### PEM parsers stricter than OpenSSL's

TrustedQSL reads each certificate with OpenSSL's PEM reader (`src/openssl_cert.cpp:424`). Go's
PEM and certificate parsers are stricter, so `ParseTQ6` refuses bytes after the certificate
inside a PEM block, a line whose first non-blank character is `-` after the data (a BEGIN line
there also ends the block), and a non-certificate block whose header has a line without a `:`.
OpenSSL accepts all three, and the library's `testdata/pem/openssl.txt` has a row for each. A
`.tq6` with such a flaw can load in TrustedQSL and fail here.