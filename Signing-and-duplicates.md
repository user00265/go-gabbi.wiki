# Signing and duplicates

This page follows a log through TrustedQSL's application and its converter, and shows the
go-gabbi calls that do the same work. Start with
[Library and application boundary](https://github.com/user00265/go-gabbi/wiki/Library-and-application-boundary)
if you have not read it.

## What TrustedQSL's application does

`MyFrame::SignLogFile` drives one signing run, and `ConvertLogFile` wraps it
(`apps/tqsl.cpp:2083`, `2663`). The steps, in order:

| Step | What happens | Source |
|---|---|---|
| Certificates | on the command line, lists certificates for the location's callsign and DXCC entity. When none is valid, the run ends with status 4 before the log is read. `SignLogFile`'s default `logverify` of -1 selects every usable certificate and jumps past this check | `apps/tqsl.cpp:2125-2139`, `2165`, `2227-2236`, `2249`, `apps/tqslapp.h:149` |
| Database lock | takes the lock on the duplicate database. In batch mode a busy database ends the run with status 13 | `apps/tqsl.cpp:2260-2274` |
| Date range | shows the QSO Date Range dialog, unless the `DateRange` preference is off or `-d` or a restart suppresses it. `-b` and `-e` set the dates from the command line | `apps/tqsl.cpp:2293-2316`, `6431-6435` |
| Converter options | allow bad callsigns, allow duplicates, ignore seconds, ignore callsigns, application name, station data handling | `apps/tqsl.cpp:2317-2327` |
| Loop | asks the converter for one record at a time and writes each one followed by a newline | `apps/tqsl.cpp:2339-2374` |
| Problems | counts out-of-range QSOs, asks for a passphrase, counts duplicates, reports each error | `apps/tqsl.cpp:2406-2526` |
| After the loop | applies the duplicate policy | `apps/tqsl.cpp:2565-2632` |
| Output | deletes an empty output file, otherwise commits or rolls back the duplicate database | `apps/tqsl.cpp:2730-2780` |

The date-range dialog accepts a blank date, or one that `tqsl_initDate` reads and
`tqsl_isDateValid` accepts, and answers `Start date is invalid` or `End date is invalid`
otherwise (`apps/tqsl.cpp:468-484`). The output is gzip at level 9 (`apps/tqsl.cpp:2689`).
The application names itself in the ident as `TQSL V` plus its version
(`apps/tqsl.cpp:2090`, `2325`).

### The `-a` actions

`-a` takes `abort`, `compliant`, `all` or `ask`, and anything else exits with a syntax
error (`apps/tqsl.cpp:6682-6700`). Leaving it out selects the unspecified action, which
`SignLogFile` treats like `ask` (`apps/tqsl.cpp:6409`, `2495-2497`, `2578`) and whose
dialog adds a note for logger vendors (`apps/tqsl.cpp:558-570`).

| `-a` | While reading (batch mode) | After the loop, with duplicates |
|---|---|---|
| `abort` | stops at the first bad or duplicate QSO (`apps/tqsl.cpp:2486-2490`) | rolls back and exits 14 (`apps/tqsl.cpp:2565-2574`). A bad QSO ends the run with status 8 (`apps/tqsl.cpp:2539-2541`, `2642-2643`) |
| `compliant` | skips the QSO and goes on (`apps/tqsl.cpp:2491-2494`, `2523-2524`) | writes the new QSOs and exits 9 (`apps/tqsl.cpp:2621-2631`, `2644-2645`) |
| `all` | the same as `compliant` | rolls back, deletes the output and signs the whole log again with duplicates allowed (`apps/tqsl.cpp:2616-2619`, `2712-2727`) |
| `ask` | shows an Ignore or Cancel dialog for the first error of a pass. Ignore sets `ignore_err`, a local of `SignLogFile` that is not reset within that pass, so later errors of that pass get no dialog. A restart calls `SignLogFile` again (`apps/tqsl.cpp:2097`, `2500-2524`, `2709-2716`) | shows the Previously Signed QSOs dialog (`apps/tqsl.cpp:2578-2597`) |

The exit numbers come from the enum at `apps/tqslapp.h:77-94`.

`compliant` is the name on the command line. The program calls it `TQSL_ACTION_NEW`
(`apps/tqsl.cpp:6685-6686`). Without `-x`, every action shows the Ignore dialog for the first error
(`apps/tqsl.cpp:2485-2500`). The Previously Signed QSOs dialog explains the choice in its text
(`apps/tqsl.cpp:529-543`) and has the buttons `New QSOs Only`, which is left out when every QSO
is a duplicate, `Cancel` and `Re-Upload QSOs` (`apps/tqsl.cpp:599-602`). `Re-Upload QSOs` asks
for confirmation (`apps/tqsl.cpp:622-633`), then rolls back and restarts, the same restart
that `all` does (`apps/tqsl.cpp:2588-2596`). A restart pass
sets `allow_dupes`, which skips the date dialog and leaves the duplicate database closed
(`apps/tqsl.cpp:2104-2107`, `2294`, `src/tqslconvert.cpp:1200-1201`).

A test-signing run (`-z`) signs and then rolls the database back instead of committing, and
it keeps its output file (`apps/tqsl.cpp:6457`, `2776-2778`, `2798`).

## What the converter does

For each log record `tqsl_getConverterGABBI` returns one or more GAbbI records. The order
inside the library (`src/tqslconvert.cpp`):

1. Opens the duplicate database unless duplicates are allowed (`1200-1201`), which also starts
   its transaction (`886-887`).
2. Returns the `TQSL_IDENT` record first (`1228-1229`, `896-917`). It infers a missing band
   from the frequency, except for that first record (`1232-1236`).
3. Rejects a QSO without callsign, band, mode, date or time (`1343-1371`).
4. Applies the date filter, answering `TQSL_DATE_OUT_OF_RANGE` (`1374-1388`).
5. Uppercases and maps the values, and checks the callsign unless bad calls are allowed
   (`1390-1490`).
6. Finds a certificate for the callsign, DXCC entity and QSO date (`571-599`, `1532-1561`). A
   date that no matching certificate covers gets its own error, `TQSL_CERT_DATE_MISMATCH`
   (`1551-1554`). With `-f update`, the `MY_CALL` and `MY_DXCC` of the log pick the callsign and
   entity (`1499-1530`, `apps/tqsl.cpp:6704-6710`).
7. Returns a `tCERT` the first time a certificate is used, then a `tSTATION` (`1562-1580`,
   `1806-1816`).
8. Builds the signed `tCONTACT` and checks the duplicate database (`1820-1967`).

The duplicate check at step 8 works on two keys. The old key is the sign data plus the
certificate serial. The current key is the certificate's callsign followed by the QSO details
(`src/tqslconvert.cpp:1835-1839`). The database holds `QSOs(tContact, QTH)` and a unique index
on `tContact` (`src/tqslconvert.cpp:780-782`).

- A match on the old key is a duplicate. The converter tries to delete that row and store the
  current key (`1842-1868`).
- A match on the current key is a duplicate when the stored station details equal the current
  ones, or when a field present in both changed value. The error text then holds both
  details, and the application shows `Your QTH Details changed for this QSO` when they
  differ (`1881-1938`, `apps/tqsl.cpp:2473-2483`).
- When the details differ only because a field was added or removed, the converter treats the
  QSO as an update, tries to delete the row, and stores the QSO again (`1939-1941`, `1956`).

The delete statement reads `DELETE QSOs WHERE tContact = ?;` (`513`), the callers ignore its
result (`1853`, `1941`), and the insert is `INSERT OR IGNORE` (`484`). The row stays where it
was, so a QSO whose station only gained or lost a field is signed again on every run.
[`DupeStore`](https://pkg.go.dev/github.com/user00265/go-gabbi#DupeStore) documents what
go-gabbi does about that.

TrustedQSL's transaction belongs to the converter. `tqsl_converterCommit` and
`tqsl_converterRollBack` end it (`src/tqslconvert.cpp:2082-2110`), and `tqsl_endConverter`
rolls back what is still open (`src/tqslconvert.cpp:541-545`).

## With go-gabbi

[`Sign`](https://pkg.go.dev/github.com/user00265/go-gabbi#Sign) does the work of the loop
above and of the `-a` handling. Your application does the rest of the table: the date
dialog, the database, the dialogs and the files.

| TrustedQSL | go-gabbi |
|---|---|
| `-a abort`, `compliant`, `all` | `SignOptions.Action`: `Abort`, `Compliant`, `All` |
| `-a ask` | none. Preview, ask, then pick an action (second block below) |
| `-b`, `-e`, date dialog | `SignOptions.From`, `To` (a `Date`; [`ParseDate`](https://pkg.go.dev/github.com/user00265/go-gabbi#ParseDate) reads `YYYY-MM-DD`) |
| restart for `all` | `ErrRestart`, then `SignOptions.Restart` |
| `uploaded.db` and its transaction | your `DupeStore` and your transaction |
| commit or roll back after the run | `Report.Commit` |
| exit status | the error `Sign` returns. The `Sign` documentation has the table |
| ident from `iam` | `SignOptions.Ident` (`Program`, `Version`) |
| `-p` passphrase and the key store | your `crypto.Signer` inside each `Credential` |
| ignore seconds, bad calls | `SignOptions.Normalize` |
| `-f` station data from `MY_*` | none. You pass the `Station` for the run |

The ident that go-gabbi writes holds the program, its version, the library and
configuration versions and `AllowDupes`, as in
`ExampleLog V1.0 Lib: V2.8.8 Config: V11.35 AllowDupes: false`. TrustedQSL's own ident adds
the ADIF version and the writing program after those (`src/tqslconvert.cpp:909-913`).

`Sign` streams records to the writer you give it, so the writer holds a partial file when
`Sign` stops. `Report.Commit` is true only when `Sign` returns nil. Under `Abort` a duplicate
or bad QSO stops the run with its error. Under `All`, a duplicate makes `Sign` return
`ErrRestart` after reading the whole input, and you sign again with `Restart` set. That pass
does not touch the store.

### A complete run

This is the README's sketch with a loop added for the restart. The README itself uses
`Compliant` and no loop. You supply `db` (a `*sql.DB`), `newStore` (returns your `DupeStore`
for a transaction), the parsed `cfg`, the credentials `creds`, the station `st` and the QSOs.
`qsos` is a slice, so every pass can replay it. `commit` chooses between the two orders that
TrustedQSL has. With `true` the loop commits when the run ends, as `ConvertLogFile` does when it
signs to a file (`apps/tqsl.cpp:2776-2780`). With `false` it returns the open transaction
instead, so that you can upload first, as `UploadLogFile` does (`apps/tqsl.cpp:2974-2992`). The
[Network service](https://github.com/user00265/go-gabbi/wiki/Network-service) page has that
half.

```go
opt := gabbi.SignOptions{
        Action: gabbi.All,
        Ident:  gabbi.Ident{Program: "MyLogger", Version: "1.0"},
}
for {
        tx, err := db.BeginTx(ctx, nil)
        if err != nil {
                return nil, nil, err
        }
        opt.Dupes = newStore(tx)

        var tq8 bytes.Buffer
        zw := gzip.NewWriter(&tq8)
        report, err := gabbi.Sign(ctx, zw, cfg, creds, st, slices.Values(qsos), opt)
        if err == nil {
                err = zw.Close()
        }
        if err == nil && report.Commit {
                if commit {
                        if err := tx.Commit(); err != nil {
                                return nil, nil, err
                        }
                        return tq8.Bytes(), nil, nil
                }
                return tq8.Bytes(), tx, nil
        }
        tx.Rollback()
        if errors.Is(err, gabbi.ErrRestart) {
                opt.Restart = true
                continue
        }
        return nil, nil, err
}
```

Each pass opens its own transaction and its own buffer. What happens to the transaction on each
path:

- A pass that signs and has `Report.Commit` set is committed when `commit` is true. When `commit`
  is false the loop returns the open transaction and you must commit or roll it back.
- Any other pass is rolled back and its buffer dropped, and the function returns no
  transaction.
- `ErrRestart` is the only error that loops. The restart pass leaves the store alone, so the
  transaction opened for it commits nothing.

A failed commit returns no bytes, so the caller has nothing to upload. The `.tq8` is the GAbbI text,
gzipped, so the buffer goes through `gzip.Writer`.

Any other error ends the run, and the loop returns it after the rollback. A per-QSO problem
arrives in `report.Results` under `Compliant` and `All`, and as a `*QSOError` under `Abort`.

### Preview before you sign

TrustedQSL's `ask` action signs the whole log, shows its dialog, and rolls the database back
if the user cancels or re-uploads (`apps/tqsl.cpp:2578-2597`). Its test-signing mode always
rolls back. In go-gabbi, run a pass you roll back, count the duplicates, show your dialog,
then run the block above with `All` (re-upload) or `Compliant` (new QSOs only). The recipe
stands in for the `ask` dialog only. Test signing (`-z`) keeps its output file, and its
counterpart is the complete run above with a rollback in place of the commit.

```go
tx, err := db.BeginTx(ctx, nil)
if err != nil {
        return 0, 0, err
}
defer tx.Rollback()
opt := gabbi.SignOptions{Action: gabbi.Compliant, Dupes: newStore(tx)}
report, err := gabbi.Sign(ctx, io.Discard, cfg, creds, st, slices.Values(qsos), opt)
if err != nil && !errors.Is(err, gabbi.ErrNoQSOs) {
        return 0, 0, err
}
return report.Signed, report.Duplicates, nil
```

`ErrNoQSOs` covers an empty input and the case where every QSO was a duplicate, out of range or
bad, and `report` still holds the counts. The preview signs every QSO once more than a single
run would, which matters when the key lives in a KMS or an HSM.

### The lower level

[`Writer`](https://pkg.go.dev/github.com/user00265/go-gabbi#Writer) signs one QSO per call
with no duplicate store and no date filter. Use it when you decide about duplicates
yourself, or want each QSO's own error. It writes the ident, `tCERT` and `tSTATION` records
when they are due, and nothing for a QSO it rejects. `Sign` instead leaves the `tCERT` and
`tSTATION` of a rejected QSO in the output, as TrustedQSL does
(`apps/tqsl.cpp:2338-2373`).

```go
written := 0
var tq8 bytes.Buffer
zw := gzip.NewWriter(&tq8)
w := gabbi.NewWriter(zw, cfg, gabbi.Ident{Program: "MyLogger", Version: "1.0"}, gabbi.NormalizeOptions{})
for _, q := range qsos {
        if err := w.WriteQSO(cred, st, q); err != nil {
                var qe *gabbi.QSOError
                if errors.As(err, &qe) {
                        continue
                }
                return nil, err
        }
        written++
}
if written == 0 {
        return nil, gabbi.ErrNoQSOs
}
if err := zw.Close(); err != nil {
        return nil, err
}
return tq8.Bytes(), nil
```

Here `cred` is one `Credential`. A `*QSOError` means nothing was written for that QSO, and
you skip it. Any other error ends the run. The count makes a run in which every QSO is rejected
return `ErrNoQSOs`. Without it the function would return a `.tq8` that holds no contact.

## What your application still does

- Choose the station and certificate, and ask for a passphrase if your key store needs one.
- Convert the log into `QSO` values, with the `Station` for each.
- Collect the date range and pass it as `From` and `To`.
- Open a transaction, commit it only on `Report.Commit`, and implement the store.
- Keep the input replayable for the restart.
- Write the `.tq8` to a buffer or temporary file and discard it when `Commit` is false.
- Show duplicates and errors to the user. `Result.OldDetails` and `NewDetails` carry the
  station details for a duplicate whose station changed.
- Upload the file. TrustedQSL's own upload commits the duplicate database only after the upload
  succeeds (`apps/tqsl.cpp:2974-2992`). See
  [Network service](https://github.com/user00265/go-gabbi/wiki/Network-service).