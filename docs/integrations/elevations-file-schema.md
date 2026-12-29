---
title: Elevations File Schema
sidebar_position: 2.5
description: Schema reference for version 1.0 of the winbidpro-elevations JSON format, for developers of takeoff and estimating software.
---

The winbidpro-elevations format is a JSON file that sends storefront and curtain wall elevations to WinBidPro. This page is the reference for version 1.0. It is for developers who write these files from takeoff or estimating software. It lists every property and its limits, the rules WinBidPro checks when a file loads, and how the format changes from one version to the next.

A file carries shapes and quantities only. The estimator picks the framing system, finish, and labor in WinBidPro after the file loads.

To import a file, see worked examples, or look up the messages WinBidPro shows, read [Elevations File (Import)](./elevations-file.md).

## At a glance

| Item | Value |
|---|---|
| Format name | `winbidpro-elevations` |
| Version | `"1.0"` |
| Schema | [https://docs.winbidpro.com/schemas/elevations/v1.json](https://docs.winbidpro.com/schemas/elevations/v1.json), which is also its `$id` |
| Schema dialect | JSON Schema draft 2020-12 |
| File | One JSON document in UTF-8, with a `.json` extension |
| File size | At most 2 MB (2,097,152 bytes) |
| Elevations | 1 to 200 per file |
| Nesting | At most 64 levels of objects and arrays, counting the top-level object |
| Units | `inches` or `millimeters`, for the whole file |

To let editors and validators find the schema, put this line right after the opening `{` of the file. WinBidPro ignores it.

```json
"$schema": "https://docs.winbidpro.com/schemas/elevations/v1.json",
```

Example files: [minimal.json](pathname:///schemas/elevations/examples/minimal.json), [storefront.json](pathname:///schemas/elevations/examples/storefront.json), and [millimeters.json](pathname:///schemas/elevations/examples/millimeters.json). Each one passes the schema and loads in WinBidPro without problems.

## Document structure

The file is one object. Its `elevations` array holds an object for each elevation, and each elevation can hold horizontals, knee walls, and a rake. A property not marked optional is required.

```text
root                                 object
├── $schema                          string, optional
├── format                           string
├── version                          string
├── units                            string
├── source                           object, optional
│   ├── name                         string, optional
│   └── version                      string, optional
└── elevations                       array of objects
    └── each elevation               object
        ├── mark                     string
        ├── description              string, optional
        ├── quantity                 integer, optional
        ├── width                    number
        ├── height                   number
        ├── panels                   integer, optional
        ├── bays                     array of numbers, optional
        ├── intermediateHorizontals  integer, optional
        ├── horizontals              array of objects, optional
        │   └── each horizontal      object
        │       ├── height           number
        │       └── bays             array of integers, optional
        ├── kneeWalls                array of objects, optional
        │   └── each knee wall       object
        │       ├── height           number
        │       └── bays             array of integers
        └── rake                     object, optional
            ├── leftHeight           number
            └── rightHeight          number
```

## Property reference

Each table gives a property's JSON type, whether it is required, its default, the limits the schema sets, and what it means. A dash means there is none. WinBidPro enforces the same limits when the file loads, along with the [rules beyond the schema](#rules-beyond-the-schema). Every length is in the file's `units`. The drawing under [Measuring](./elevations-file.md#measuring) in the user guide shows how each length is measured.

### Root object

| Property | Type | Required | Default | Limits | Meaning |
|---|---|---|---|---|---|
| `$schema` | string | No | — | — | The schema URL, for editors and validators. WinBidPro ignores it. |
| `format` | string | Yes | — | Exactly `"winbidpro-elevations"` | Says that the file is an elevations file. |
| `version` | string | Yes | — | Matches `^1\.[0-9]+$` | The format version the file follows, such as `"1.0"`. See [Versions and compatibility](#versions-and-compatibility). |
| `units` | string | Yes | — | `"inches"` or `"millimeters"` | The unit of every length in the file. See [Units and tolerances](#units-and-tolerances). |
| `source` | object | No | — | — | The program that wrote the file. See [Source](#source). |
| `elevations` | array of objects | Yes | — | 1 to 200 items | One entry for each elevation. See [Elevation](#elevation). |

### Source

| Property | Type | Required | Default | Limits | Meaning |
|---|---|---|---|---|---|
| `name` | string | No | — | Up to 100 characters | The name of the program that wrote the file. |
| `version` | string | No | — | Up to 100 characters | That program's version. |

WinBidPro shows `name` and `version` in the status box when the file loads, after the number of elevations. It shows `version` only with a `name`, so send `name` whenever you send `version`.

WinBidPro is more lenient with `source` than the schema is. It trims spaces from both ends of each value, and it shortens a value longer than 100 characters to its first 100 rather than refusing the file. It ignores a value that is empty or isn't text, and a `source` that isn't an object. The schema refuses a value over 100 characters, a value that isn't text, and a `source` that isn't an object.

### Elevation

| Property | Type | Required | Default | Limits | Meaning |
|---|---|---|---|---|---|
| `mark` | string | Yes | — | 1 to 50 characters, not only spaces | The elevation's mark. It must be unique in the file, ignoring case. |
| `description` | string | No | — | Up to 200 characters | The elevation's description. |
| `quantity` | integer | No | `1` | 1 to 400 | How many of this elevation the job has. |
| `width` | number | Yes | — | Greater than 0 | Rough opening width. |
| `height` | number | Yes | — | Greater than 0 | Rough opening height. With a `rake`, the height of the higher side. |
| `panels` | integer | No | `1`, or the number of `bays` | 1 to 200 | The number of equal bays. Leave it out when you send `bays`. If you send both, they must agree. |
| `bays` | array of numbers | No | Equal bays | 1 to 200 items, each greater than 0 | Bay widths from left to right, measured between vertical centerlines. The first and last bays run to the edges of the rough opening. The widths must add up to `width`. |
| `intermediateHorizontals` | integer | No | `0` | 0 to 50 | The number of full-width horizontals. WinBidPro spaces them so that the rows come out equal for the framing system the estimator picks. Don't combine with `horizontals`. |
| `horizontals` | array of objects | No | None | Up to 50 items | Horizontals at given heights. See [Horizontal](#horizontal). Don't combine with `intermediateHorizontals`. |
| `kneeWalls` | array of objects | No | None | Up to 200 items | Knee walls that raise the sill of the bays they list. See [Knee wall](#knee-wall). |
| `rake` | object | No | Flat top | — | A straight sloped top across the full width. See [Rake](#rake). |

### Horizontal

| Property | Type | Required | Default | Limits | Meaning |
|---|---|---|---|---|---|
| `height` | number | Yes | — | Greater than 0 | Height of the horizontal's centerline above the bottom of the rough opening. It must be below the elevation's `height`. |
| `bays` | array of integers | No | Every bay | At least 1 item, each from 1 to 200 | The bays the horizontal crosses, numbered from 1 at the left. Each must be a bay the elevation has. |

### Knee wall

| Property | Type | Required | Default | Limits | Meaning |
|---|---|---|---|---|---|
| `height` | number | Yes | — | Greater than 0 | Height of the top of the knee wall above the bottom of the rough opening. It must be below the elevation's `height`. |
| `bays` | array of integers | Yes | — | At least 1 item, each from 1 to 200 | The bays that sit on this knee wall, numbered from 1 at the left. Each must be a bay the elevation has, and a bay can sit on only one knee wall. |

### Rake

| Property | Type | Required | Default | Limits | Meaning |
|---|---|---|---|---|---|
| `leftHeight` | number | Yes | — | Greater than 0 | Height of the top edge at the left edge of the rough opening. |
| `rightHeight` | number | Yes | — | Greater than 0 | Height of the top edge at the right edge of the rough opening. |

The top edge runs straight between the two points. The higher side must equal the elevation's `height`, and the two sides must differ.

### What each property becomes

Each entry becomes a standard elevation that the estimator can edit like any other:

- `mark`, `description`, and `quantity` become the elevation's mark, description, and **Quantity**. `width`, `height`, and `panels` become **Original Width**, **Original Height**, and **Panels** on the [Elevation tab](../drawing-elevations/elevation.mdx).
- `bays` become fixed panel widths on the [Adjust Panels tab](../drawing-elevations/adjust.mdx), worked out for the framing system the estimator picks. The largest group of equal panels stays flexible, so that it absorbs caulk joints and rounding.
- `horizontals` and `intermediateHorizontals` become horizontals on the [Horizontals tab](../drawing-elevations/horizontals.mdx), using the framing system's horizontal assembly.
- `kneeWalls` become bulkheads on the Adjust Panels tab, the same as **Add Bulkhead**.
- `rake` becomes a top rake on the [Rakes tab](../drawing-elevations/rakes.mdx).

## Rules beyond the schema

The schema checks types, required properties, and the limits in the tables above. It can't compare one value with another, so WinBidPro checks the rules below when the file loads. An elevation that breaks one of them still loads, but its row shows the problem and can't be imported.

WinBidPro checks a rule only when the values it compares are valid. For example, it doesn't compare `bays` with `width` when `width` is missing. Fixing one problem can therefore reveal another.

### Within an elevation

An elevation's bay count is the number of widths in `bays` if it has them, otherwise `panels`, otherwise 1.

- The widths in `bays` add up to `width`. The sum must differ from `width` by less than 1/16 inch (1.5875 mm).
- When an elevation has both `panels` and `bays`, `panels` equals the number of widths in `bays`.
- Every bay number in a horizontal or knee wall is from 1 to the bay count.
- Every horizontal and knee wall `height` is less than the elevation's `height`. This comparison is exact, with no tolerance. With a rake, `height` is the higher side, and WinBidPro doesn't compare horizontals or knee walls with the sloped top.
- No two horizontals at the same height share a bay. Heights less than 1/64 inch (0.396875 mm) apart count as the same height. A horizontal without `bays` crosses every bay, so it shares a bay with any other horizontal at its height.
- Each bay sits on at most one knee wall, so a bay number can appear in only one knee wall's `bays`.
- Every knee wall lists its `bays`. Unlike a horizontal, a knee wall has no default. The schema requires this too.
- A rake's `leftHeight` and `rightHeight` differ by at least 1/64 inch (0.396875 mm). For a flat top, leave `rake` out.
- A rake's higher side differs from the elevation's `height` by less than 1/16 inch (1.5875 mm).
- An elevation doesn't combine `intermediateHorizontals` greater than 0 with a non-empty `horizontals` list. `"intermediateHorizontals": 0` next to `horizontals` is fine.

### Across the file

- Marks are unique, ignoring case and spaces at either end, so `"SF1"`, `"sf1"`, and `" SF1 "` are the same mark. WinBidPro flags every entry that uses a repeated mark, not only the later ones. Entries with other problems count too.

### Whole file or one elevation

WinBidPro refuses the whole file, and loads nothing, when the file itself is wrong. It checks for these problems in this order and reports the first one it finds:

1. The text isn't valid JSON. This includes nesting deeper than 64 levels and more text after the end of the document.
2. The top level isn't an object.
3. The file is larger than 2 MB.
4. `format` isn't exactly `"winbidpro-elevations"`.
5. `version` isn't text in the form major.minor, or its major version isn't 1.
6. `units` isn't exactly `"inches"` or `"millimeters"`.
7. `elevations` is missing, isn't an array, or is empty.
8. `elevations` has more than 200 entries.

Any other problem stays on its elevation, including every rule above and an entry that isn't an object. The file loads, that row shows its problems in the Status column and can't be imported, and the other rows import as usual. A row with several problems lists them all.

For the exact messages, see [When a file is refused](./elevations-file.md#when-a-file-is-refused) in the user guide.

### Checked when you import

Some checks wait until the import, because they depend on the job and the framing system rather than on the file:

- Every row needs a framing system.
- A row with horizontals, from either `horizontals` or `intermediateHorizontals`, needs a framing system with a horizontal assembly.
- A mark the job already has, ignoring case and spaces at either end, replaces that elevation. WinBidPro asks first.

See [Import a file in WinBidPro](./elevations-file.md#import-a-file-in-winbidpro) in the user guide.

## Parsing details

- Property names are case-sensitive. WinBidPro ignores `Width`, so an elevation that spells it that way has no `width`.
- WinBidPro ignores properties it doesn't know, at every level, and the schema allows them. This is also how a file from a newer 1.x version loads.
- `null` counts as left out. An optional property set to `null` takes its default, and a required property set to `null` is missing. The schema doesn't allow `null`, so leave the property out if you validate your files.
- Lengths must be JSON numbers, such as `48`, `120.5`, or `1.2e2`. Text such as `"48"` or `10'-0"` isn't a number, and that elevation can't be imported.
- `quantity`, `panels`, `intermediateHorizontals`, and bay numbers are whole numbers. They accept a decimal point with no fraction, such as `2.0`, but not `2.5` or `"2"`. JSON Schema draft 2020-12 also counts `2.0` as an integer.
- Text properties must be JSON strings. A mark written as a number, such as `101`, counts as missing, so write `"101"`.
- WinBidPro trims spaces from both ends of `mark`, `description`, and the `source` properties, and it applies their length limits after trimming. A `description` of only spaces counts as none. WinBidPro doesn't trim `format`, `version`, or `units`. They must match exactly, including case.
- A `source` name or version longer than 100 characters is shortened to its first 100 characters, not refused.
- Text that looks like a date stays exactly as written. A mark of `"2024-01-02"` stays `2024-01-02`.
- Bay numbers can be in any order, and a number repeated in one list counts once.
- If an object has the same property twice, WinBidPro uses the last one. Other tools may not, so write each property once.
- The file holds one JSON document. More text after its closing `}` makes the file invalid, and WinBidPro refuses it.
- Objects and arrays can nest at most 64 levels deep, counting the top-level object. An elevations file needs 6 at most, so the limit only matters for properties WinBidPro ignores.
- Write standard JSON. WinBidPro's parser also accepts some things that aren't JSON, such as comments, trailing commas, and single-quoted strings, and it reads `010` as the octal number 8. Don't rely on any of these. Schema validators and most other tools refuse them.
- Save the file as UTF-8. A byte order mark is optional. A file in another encoding, such as Windows-1252, still loads, but its accented letters become the replacement character (U+FFFD) without a warning.

## Units and tolerances

`units` applies to every length in the file: `width`, `height`, the widths in `bays`, each horizontal and knee wall `height`, and a rake's `leftHeight` and `rightHeight`. Counts and bay numbers have no unit. A file can't mix units.

When the file loads, WinBidPro converts every length once, from the file's unit to the job's unit, at exactly 25.4 mm per inch. A metric job uses millimeters, and any other job uses inches. WinBidPro doesn't round the converted lengths, so send them at the precision your software has.

WinBidPro compares lengths in inches, dividing millimeters by 25.4 first, so each tolerance is the same in either unit:

| Comparison | Passes when |
|---|---|
| The sum of `bays` and `width` | They differ by less than 1/16 inch (1.5875 mm) |
| A rake's higher side and the elevation's `height` | They differ by less than 1/16 inch (1.5875 mm) |
| A rake's `leftHeight` and `rightHeight` | They differ by at least 1/64 inch (0.396875 mm) |
| Two horizontals that share a bay | Their heights differ by at least 1/64 inch (0.396875 mm) |
| A horizontal or knee wall `height` and the elevation's `height` | It is less, compared exactly |

If you round bay widths, check that they still add up to `width`. With many bays, rounding each one to a whole millimeter can put the sum off by more than 1.5875 mm.

## Versions and compatibility

- `version` is text in the form major.minor, such as `"1.0"`. A number such as `1.0` is refused.
- Version 1.0 is the current version. Write `"1.0"` unless the file uses properties from a later 1.x version. A higher number makes a WinBidPro that reads only 1.0 show a notice.
- A 1.x release only adds optional properties. A file that is valid for 1.0 stays valid in every later 1.x version, and the schema at v1.json covers all of them.
- A file with a newer 1.x number than the WinBidPro that opens it still loads. WinBidPro skips the properties it doesn't know and says so in the status box. The rest of the file imports as usual.
- WinBidPro refuses any other major version, such as `"0.9"` or `"2.0"`.
- A change that would break existing files gets a new major version and a new schema URL.

The [Versions](./elevations-file.md#versions) section of the user guide shows the notice WinBidPro gives for a newer 1.x file.

## Validating a file

- With the `$schema` line in the file, editors that support JSON Schema check the file as you type and suggest property names.
- Any validator that supports JSON Schema draft 2020-12 can check a file, for example in your tests. Run it in draft 2020-12 mode, which the schema declares in its own `$schema` keyword.
- A validator can't check the [rules beyond the schema](#rules-beyond-the-schema), the 2 MB size limit, or the nesting limit. A file that passes the schema can still have elevations that WinBidPro can't import, so also load your output in WinBidPro.
- The schema is stricter than WinBidPro in a few places. For example, it refuses `null` in an optional property, a `source` that isn't an object, and a `source` name or version over 100 characters, all of which WinBidPro accepts. A file that passes the schema avoids these differences.

## Changelog

- 1.0: Initial release.
