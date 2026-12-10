# Stations

A station location says where the operator was when the QSOs were made: callsign, DXCC
entity, grid, zones and, for some entities, a state, province or similar. TrustedQSL stores
named station locations and signs a log against one. go-gabbi has one value for it, the
[`Station`](https://pkg.go.dev/github.com/user00265/go-gabbi#Station) struct, and keeps no
list of them. See [Library and application boundary](https://github.com/user00265/go-gabbi/wiki/Library-and-application-boundary)
for the overview.

## What TrustedQSL's application does

Adding or editing a station location opens the station location wizard. It refuses to start
when TrustedQSL holds no certificate (`apps/tqsl.cpp:1658-1660`). The wizard has two wizard
pages. The location page's `GetNext` always asks for the final page (`apps/tqslwiz.cpp:206-215`),
and `GetPage` builds only those two kinds of page (`apps/tqslwiz.cpp:128-149`):

| Wizard page | Holds | Source |
|---|---|---|
| location | the fields of the configuration's first page (callsign, DXCC entity, grid, ITU zone, CQ zone, IOTA) and, when the entity has one, the fields of the page that follows it (state, county, park and the like) | `apps/tqslwiz.cpp:792-888`, `886-982`, `428-453`, `564-573` |
| final | a name for the location | `apps/tqslwiz.cpp:1316-1370` |

The wizard's constructor builds the controls for the first configuration page, then,
whatever the entity, builds a second set from configuration page 2, with the comment
"Always use page #2 (USA) as it has the maximum number of fields"
(`apps/tqslwiz.cpp:790-982`, `891-894`). A text field on that page gets a text box, and a
list field a drop-down (`apps/tqslwiz.cpp:939-955`). `UpdateFields` later fills those
controls from the entity's own following page and shows them beside the zone and IOTA
boxes (`apps/tqslwiz.cpp:428-453`, `564-573`). Wizard page and configuration page are
different things. The library's own calls, such as
`tqsl_getNextStationLocationCapturePage`, count configuration pages. A configuration page
`follows` another, and may depend on the value of one of its fields
(`src/location.cpp:2182`, `2341-2358`). A comment lists the wizard's assumptions, which it
calls more strict than the page layouts: the first page is always page 1, its order is
call, DXCC, grid, ITU, CQ, IOTA, and there is either one page or at most two, with no
dependencies of dependencies (`apps/tqslwiz.cpp:757-764`).

### Fields and checks

| Field | What the wizard shows | Checks |
|---|---|---|
| `CALL` | a list of the callsigns of TrustedQSL's certificates, with `[None]` first (`src/location.cpp:1807-1858`) | `[None]` is allowed for the call only (`apps/tqslwiz.cpp:1033`) |
| `DXCC` | the entities of that callsign's certificates, or every entity for `[None]` (`src/location.cpp:1890-1948`) | none of its own: the validation has no branch for it (`apps/tqslwiz.cpp:1016-1187`) |
| `GRIDSQUARE` | a text box, 17 characters wide (`apps/tqslwiz.cpp:818-820`) | see below |
| `ITUZ`, `CQZ` | lists from the configured range, narrowed by the entity's zone map (`src/location.cpp:2096-2116`) | the pair must fit the entity's and the primary subdivision's zone map (`src/location.cpp:2124-2158`) |
| `IOTA` | a text box | six characters, a continent prefix and a number (`apps/tqslwiz.cpp:1143-1170`) |
| subdivisions | lists, shown when a second configuration page exists for the entity (`apps/tqslwiz.cpp:430-453`, `566-573`) | a message `You must select a ...` when the configuration flags the field (`apps/tqslwiz.cpp:1199-1206`) |

A bad zone pair is reported with the text `Invalid zone selections for ...`
(`src/location.cpp:2133`, `apps/tqslwiz.cpp:1171-1186`).

The wizard recognizes the primary subdivision fields `US_STATE`, `CA_PROVINCE`, `RU_OBLAST`,
`CN_PROVINCE`, `AU_STATE`, `JA_PREFECTURE` and `FI_KUNTA`, the secondary ones `US_COUNTY`
and `JA_CITY_GUN_KU`, and the park fields `US_PARK`, `DX_US_PARK` and `CA_US_PARK`
(`apps/tqslwiz.cpp:63-94`).

### Grid square

For each comma-separated token the wizard calls `tqsl_verifyGridFormat`
(`apps/tqslwiz.cpp:1050-1058`). The function uppercases the text, trims it and cuts it to 12
characters for a single grid or 6 for a list member (`src/location.cpp:633-638`). It accepts
2, 4, 6, 8, 10 or 12 characters, 8 or more only for a single grid (`src/location.cpp:639-652`).
For a failure the wizard builds a message that starts with the grid text, such as
`<grid>: Invalid Grid Field`, `Invalid Grid Square`, `Invalid Grid Subsquare`,
`Invalid Grid Sub-subsquare` or `Invalid Gridsquare Format`. It keeps only the first message
(`apps/tqslwiz.cpp:1059-1085`, each guarded by `valMsg.IsEmpty()`).

A well-formed grid is then checked against the entity and the primary subdivision with
`tqsl_validateVUCCGrid`. A mismatch is only a warning that ends with `Click 'Next' again
to use it anyway` (`apps/tqslwiz.cpp:1097-1135`). The text is the one the wizard
stores back in the field (`apps/tqslwiz.cpp:1137-1141`).

The wizard can fill a new location's grid, zones and subdivision from address information it
gets for the callsign (`apps/tqslwiz.cpp:274-308`, `481-507`). That information is compiled in
only when `USE_ADDRESS_INFO` is defined (`apps/tqsl.cpp:4803`, `4856`), and no file in the
2.8.8 source tree defines it.

### What happens at Next

`validate()` collects one message: a missing flagged field (`apps/tqslwiz.cpp:1199-1206`), a bad
IOTA (`1143-1170`), a grid error or a grid that does not fit (`1038-1135`) or a zone error
(`1171-1186`). `OnPageChanging` runs `validate()`. When there is any message and the user is
going forward, the handler vetoes the move if `allowBadGrid` is false or the grid text changed,
and sets `allowBadGrid` when the text did not change. Otherwise it clears both flags and lets
the move through. It then shows the message unless `invalidGrid` is set
(`apps/tqslwiz.cpp:1264-1282`). The handler does not look at which message it holds, so the
first Next with the grid text unchanged is stopped and arms the override, and the Next after
that goes on. If the grid text was edited just before the first Next, that Next is stopped
without arming it, and the one after is stopped and arms it.
`gridChanged` is set in `TransferDataFromWindow` (`apps/tqslwiz.cpp:1221-1262`). This is read
from the code, including the order of the wizard's events. Nobody has run the wizard to
confirm it. The final page's validation checks only the name (`apps/tqslwiz.cpp:1373-1429`),
and the lines of `tqsl_saveStationLocationCapture` check the name and write the location, with no
test of the flagged fields (`src/location.cpp:3540-3596`).

### Name, saving and loading

The final page requires a non-empty name and refuses one that another location already has
(`apps/tqslwiz.cpp:1384-1401`, `1424-1426`). On finish the application sets the name and saves
(`apps/tqsl.cpp:1681-1682`) into a file called `station_data` in TrustedQSL's base directory
(`src/location.cpp:2858-2863`).

When TrustedQSL loads a saved location it matches each list value to the configured values
ignoring case. A value that no longer matches is left unselected, and an unmatched zone is
reported (`src/location.cpp:2943-2972`, `2985-2992`). The application then shows
the message plus `The invalid data was ignored.` (`apps/tqsl.cpp:1848-1853`).

## What `libtqsllib` does for it

| Call | Does | Source |
|---|---|---|
| `tqsl_initStationLocationCapture` | builds every page from the configuration, then fills page 1 | `src/location.cpp:2209-2242` |
| `tqsl_updateStationLocationCapture` | refreshes lists and the zone check for the current page | `src/location.cpp:2261-2270` |
| `tqsl_setLocationFieldCharData` | sets a text field, cutting it to the field's length | `src/location.cpp:2706-2750` |
| `tqsl_setLocationField` | sets a field by id on any configuration page. For a list field it goes through the items once. For each item it first compares the value with the item's text ignoring case, then tries a fuzzy match against the item's label | `src/location.cpp:4114-4190` |
| `tqsl_verifyGridFormat` | the grid form check | `src/location.cpp:627-691` |
| `tqsl_getNextStationLocationCapturePage` | finds the page that follows | `src/location.cpp:2381-2395` |

`tqsl_setLocationField` returns 0 for a match on an item's text, -2 for a match on a label
and -1 for a list value that matches nothing (`src/location.cpp:4114-4190`). Because both
tests run item by item, a label match on an earlier item wins over a text match on a later
one. The label match lets `Texas` select `TX` (`src/location.cpp:4154-4161`).
`tqsl_setLocationFieldCharData` cuts a text value to the field's length without an error
(`src/location.cpp:2718`).

## With go-gabbi

go-gabbi has no wizard and no stored list. You build a `Station`:

```go
st := gabbi.Station{
        Call:       "KF0TST",
        DXCC:       291,
        GridSquare: "EM10dh",
        Fields:     map[string]string{},
}
missing, err := cfg.UnselectedStationFields(st)
if err != nil {
        return st, err
}
for _, id := range missing {
        value, err := ask(id)
        if err != nil {
                return st, err
        }
        st.Fields[id] = value
}
return st, cfg.ValidateStation(st)
```

`cfg` is a parsed configuration, and `ask` is your user interface: it shows a list for the
field with that GAbbI id and returns the chosen value. For DXCC 291 the first call returns
`US_STATE`. `Fields` holds the configured values, such as `TX`. A label such as `Texas` is an
error.

The calls compare with the wizard like this:

| Wizard | go-gabbi |
|---|---|
| the first Next is stopped for a missing flagged field | [`Config.UnselectedStationFields`](https://pkg.go.dev/github.com/user00265/go-gabbi#Config.UnselectedStationFields) lists the missing ids. `ValidateStation` and `Sign` accept the station without them |
| `tqsl_verifyGridFormat` per token | [`Config.ValidateStation`](https://pkg.go.dev/github.com/user00265/go-gabbi#Config.ValidateStation) applies the same rules. A token longer than allowed is an error, where the wizard cuts it |
| grid fit warning | none. Your application decides |
| IOTA check | `ValidateStation`, with the same prefixes, and three digits only |
| zone pair check | `ValidateStation`, error text `Invalid zone selections for ...` |
| list value match | exact configured value, ignoring case. No label matching |
| the station text stored beside a duplicate key | [`StationDetails`](https://pkg.go.dev/github.com/user00265/go-gabbi#StationDetails) |
| `tqsl_saveStationLocationCapture` | none. Store the `Station` yourself |

A fault in the configuration, such as a page that names a field it does not define,
makes `ValidateStation` return an error that wraps `ErrConfig` for every station. TrustedQSL
finds the same fault when it builds the pages (`src/location.cpp:2187-2193`, `2229-2234`).

Which fields exist for an entity comes from the configuration. In
`testdata/config-11.35.xml`, entities 291, 6 and 110 have `US_STATE`, `US_COUNTY` and
`US_PARK`, entity 1 has `CA_PROVINCE` and `CA_US_PARK`, 339 has `JA_PREFECTURE` and
`JA_CITY_GUN_KU`, and 5, 167 and 224 have `FI_KUNTA`.

go-gabbi has no accessor for the DXCC entity list or for the values of a list field. Read
them from the `config.xml` you hold: each value is an `enum` element with a `value`
attribute and the label as text (TrustedQSL reads the same elements at
`src/location.cpp:1991-1997`).

## What your application still does

- Ask for the callsign and DXCC entity, and keep them equal to a certificate's.
  `ErrCertMismatch` follows when they differ.
- Ask for the subdivision the entity needs, using `UnselectedStationFields`.
- Ask for zones, IOTA and park values when your users need them, and show the text of
  `ValidateStation`'s error, which names the field.
- Decide whether a well-formed grid fits the entity and subdivision. TrustedQSL warns and
  lets the user continue.
- Build the `Station` for every QSO. When your log carries `MY_*` fields, a `Station` per
  distinct set is yours to make.
- Store, name and reload your stations.

A grid is uppercased, and `StationDetails` returns the text TrustedQSL keeps beside a
duplicate key. [Signing and duplicates](https://github.com/user00265/go-gabbi/wiki/Signing-and-duplicates)
shows where that goes.

The second block shows how to separate the two error kinds that `ValidateStation` returns.

```go
switch err := cfg.ValidateStation(st); {
case errors.Is(err, gabbi.ErrInvalidStation):
        return fmt.Errorf("fix the station: %w", err)
case errors.Is(err, gabbi.ErrConfig):
        return fmt.Errorf("the configuration is faulty, do not sign: %w", err)
default:
        return err
}
```