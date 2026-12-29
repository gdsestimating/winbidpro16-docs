---
title: Elevations File (Import)
sidebar_position: 2
description: The winbidpro-elevations JSON format for sending storefront and curtain wall elevations into WinBidPro.
---

:::warning[SUBJECT TO CHANGE]

This format and this page are subject to change. We are experimenting with terminology such as **knee wall** and **bay**, instead of the traditional WinBidPro terms **bulkhead** and **panel**. We also think a better description of what WinBidPro draws is a **frame**, because an elevation encompasses more than what we render. We have not landed on exactly where we want to be.

:::

An elevations file is a JSON file that lists storefront and curtain wall elevations: their marks, quantities, rough openings, bays, horizontals, knee walls, and rakes. WinBidPro reads the file in the **Import Elevations from File** window and adds one elevation for each entry.

This page is for makers of takeoff and estimating software who want to send elevations to WinBidPro. It is also for estimators who write a file by hand or check one before they import it.

The file carries shapes and quantities only. It does not name a framing system, finish, or labor ruleset. You pick those in WinBidPro after the file loads. Doors, glass types, and curved tops are not part of version 1.0.

- JSON Schema: [https://docs.winbidpro.com/schemas/elevations/v1.json](https://docs.winbidpro.com/schemas/elevations/v1.json)
- Example files: [minimal.json](pathname:///schemas/elevations/examples/minimal.json), [storefront.json](pathname:///schemas/elevations/examples/storefront.json), [millimeters.json](pathname:///schemas/elevations/examples/millimeters.json)

## Quick start

This file has only the required fields. It describes one elevation, mark `A`, with a 48 by 84 inch rough opening.

```json
{
  "format": "winbidpro-elevations",
  "version": "1.0",
  "units": "inches",
  "elevations": [
    { "mark": "A", "width": 48, "height": 84 }
  ]
}
```

1. Copy the example and save it as a file with a `.json` extension, such as `elevations.json`.
2. In WinBidPro, open a job and choose **Job > Import Elevation(s)... > from Elevations File...**.
3. Click **Browse...** and pick the file.
4. Choose a framing system, then click **Import All**.

WinBidPro adds elevation `A` with one bay and a quantity of 1. A field you leave out takes its default. [Import a file in WinBidPro](#import-a-file-in-winbidpro) lists the other ways to open the window.

## Examples

Each example is a complete file. Copy it with the button on the code block, save it as a `.json` file, and import it. The examples start with `$schema` so that editors can check them, as described in [Schema and example files](#schema-and-example-files). WinBidPro ignores that line.

### Equal panels

```json
{
  "$schema": "https://docs.winbidpro.com/schemas/elevations/v1.json",
  "format": "winbidpro-elevations",
  "version": "1.0",
  "units": "inches",
  "elevations": [
    {
      "mark": "B",
      "description": "Three equal bays",
      "quantity": 2,
      "width": 120,
      "height": 96,
      "panels": 3
    }
  ]
}
```

`panels` splits the rough opening into that many equal bays, here three. WinBidPro works out the panel widths for the framing system you pick. `quantity` is 2, so the job gets two of this elevation.

### Unequal bays

```json
{
  "$schema": "https://docs.winbidpro.com/schemas/elevations/v1.json",
  "format": "winbidpro-elevations",
  "version": "1.0",
  "units": "inches",
  "elevations": [
    {
      "mark": "C",
      "description": "Wide center bay",
      "width": 156.5,
      "height": 108,
      "bays": [36.25, 84, 36.25]
    }
  ]
}
```

`bays` gives each bay's width from left to right, measured between vertical centerlines. The first and last bays run to the edges of the rough opening. The widths add up to the rough opening width: 36.25 + 84 + 36.25 = 156.5. WinBidPro counts the bays from the list, so you don't need `panels`. If you send it anyway, it must be 3.

### Transom and a partial horizontal

```json
{
  "$schema": "https://docs.winbidpro.com/schemas/elevations/v1.json",
  "format": "winbidpro-elevations",
  "version": "1.0",
  "units": "inches",
  "elevations": [
    {
      "mark": "D",
      "description": "Transom, with a horizontal in the side bays",
      "width": 144,
      "height": 120,
      "bays": [36, 72, 36],
      "horizontals": [
        { "height": 96 },
        { "height": 42, "bays": [1, 3] }
      ]
    }
  ]
}
```

The horizontal at 96 has no `bays`, so it crosses every bay and forms a transom. The horizontal at 42 lists bays 1 and 3, so it crosses only the side bays. The center bay stays one lite from the sill up to the transom. Each `height` is measured to the horizontal's centerline. The drawing under [Measuring](#measuring) shows this layout as SF1.

### Equally spaced horizontals

```json
{
  "$schema": "https://docs.winbidpro.com/schemas/elevations/v1.json",
  "format": "winbidpro-elevations",
  "version": "1.0",
  "units": "inches",
  "elevations": [
    {
      "mark": "E",
      "description": "Curtain wall, three equal rows",
      "width": 240,
      "height": 180,
      "panels": 4,
      "intermediateHorizontals": 2
    }
  ]
}
```

`intermediateHorizontals` is a count. Here, two full-width horizontals split the height into three rows. WinBidPro places them when you import, so that the rows come out equal for the framing system you pick. If you know the heights, use `horizontals` instead. An elevation can't have both.

### Knee walls

```json
{
  "$schema": "https://docs.winbidpro.com/schemas/elevations/v1.json",
  "format": "winbidpro-elevations",
  "version": "1.0",
  "units": "inches",
  "elevations": [
    {
      "mark": "F",
      "description": "Knee walls at two heights",
      "width": 192,
      "height": 108,
      "panels": 4,
      "kneeWalls": [
        { "height": 24, "bays": [1, 2] },
        { "height": 36, "bays": [4] }
      ]
    }
  ]
}
```

Bays 1 and 2 sit on a knee wall whose top is 24 inches above the bottom of the rough opening. Bay 4 sits on a knee wall 36 inches high. Bay 3 has no knee wall, so its sill stays at the bottom of the rough opening. Each knee wall must list its `bays`, and a bay can sit on only one knee wall.

### Rakes, high left and high right

```json
{
  "$schema": "https://docs.winbidpro.com/schemas/elevations/v1.json",
  "format": "winbidpro-elevations",
  "version": "1.0",
  "units": "inches",
  "elevations": [
    {
      "mark": "G",
      "description": "Rake, high on the left",
      "width": 96,
      "height": 120,
      "panels": 2,
      "rake": { "leftHeight": 120, "rightHeight": 100 }
    },
    {
      "mark": "H",
      "description": "Rake, high on the right",
      "width": 96,
      "height": 120,
      "panels": 2,
      "rake": { "leftHeight": 100, "rightHeight": 120 }
    }
  ]
}
```

`rake` gives the height of the top edge at the left and right edges of the rough opening. The top runs straight between those two points. `G` is high on the left. `H` is the mirror image, high on the right. In both, `height` is 120, the higher side. The two sides can't be equal. For a flat top, leave `rake` out.

### Millimeters

```json
{
  "$schema": "https://docs.winbidpro.com/schemas/elevations/v1.json",
  "format": "winbidpro-elevations",
  "version": "1.0",
  "units": "millimeters",
  "elevations": [
    {
      "mark": "J",
      "description": "Curtain wall, level 3",
      "width": 4800,
      "height": 3600,
      "bays": [1500, 1800, 1500],
      "horizontals": [
        { "height": 900 },
        { "height": 2700 }
      ]
    }
  ]
}
```

With `"units": "millimeters"`, every length in the file is in millimeters, including `bays` and each horizontal's `height`. Here the bays add up to 1500 + 1800 + 1500 = 4800. A file can't mix units. WinBidPro converts the lengths to the job's units when the file loads, so this file also works in an inch job.

### A complete job

```json
{
  "$schema": "https://docs.winbidpro.com/schemas/elevations/v1.json",
  "format": "winbidpro-elevations",
  "version": "1.0",
  "units": "inches",
  "source": { "name": "Example Takeoff", "version": "2.4" },
  "elevations": [
    {
      "mark": "SF1",
      "description": "Lobby storefront",
      "quantity": 2,
      "width": 144,
      "height": 120,
      "bays": [36, 72, 36],
      "horizontals": [
        { "height": 96 },
        { "height": 42, "bays": [1, 3] }
      ]
    },
    {
      "mark": "SF2",
      "description": "Stair storefront",
      "width": 96,
      "height": 120,
      "panels": 2,
      "kneeWalls": [{ "height": 18, "bays": [2] }],
      "rake": { "leftHeight": 120, "rightHeight": 100 }
    },
    {
      "mark": "SF3",
      "description": "Office front",
      "width": 192,
      "height": 108,
      "bays": [42, 54, 54, 42],
      "horizontals": [{ "height": 84 }],
      "kneeWalls": [{ "height": 30, "bays": [1, 4] }]
    },
    {
      "mark": "W1",
      "description": "Break room window",
      "quantity": 4,
      "width": 72,
      "height": 60,
      "panels": 2
    },
    {
      "mark": "CW1",
      "description": "Atrium curtain wall",
      "width": 300,
      "height": 216,
      "panels": 5,
      "intermediateHorizontals": 2
    }
  ]
}
```

This file describes five elevations. `source` names the program that wrote the file, and the status box shows it when the file loads: Loaded 5 elevation(s) from Example Takeoff 2.4. Each elevation sends only the fields it needs. `SF2` combines a knee wall with a rake, and `SF3` combines a horizontal with knee walls. The marks are unique in the file, ignoring case. The drawing under [Measuring](#measuring) shows `SF1` and `SF2`.

## Import a file in WinBidPro

Open the **Import Elevations from File** window from any of these places:

- **Job > New Job from Elevations File...** starts a new job. Fill in the New Job window as usual. The import window opens after WinBidPro creates the job.
- **Job > Import Elevation(s)... > from Elevations File...** adds elevations to the open job.
- In the job explorer, right-click the job and choose **Import Elevation(s)... > from Elevations File...**.
- In the New Elevation window, choose **Import from > Elevations file**.

Then:

1. Click **Browse...** and pick the file. The status box says how many elevations loaded, how many can't be imported, and what to do next.
2. Choose a **Framing System**. The list shows the framing systems already in the job. Click the **Browse...** button next to it to pick one from the catalog.
3. Optionally, choose a **Labor Ruleset** and a **Finish**. Rows without a finish use the job default.
4. Click **Import Selected** to import the rows you selected, or **Import All**.

A framing system, labor ruleset, or finish you choose applies to the selected rows. If no rows are selected, it applies to every row.

When you import:

- Every row needs a framing system. The Status column says **Needs Framing System** until the row has one, then **Ready**.
- A row with a problem in the file shows the reason in its Status column and can't be imported. If you choose it, WinBidPro asks whether to import the other rows.
- If a row has horizontals, its framing system needs a horizontal assembly. If you choose a framing system without one, the row's Status column says **Framing system has no horizontal assembly**, and the row can't be imported until you choose another framing system.
- If a mark is already in the job, WinBidPro asks before it replaces that elevation. Marks match without regard to case. If you answer No, nothing is imported.
- If WinBidPro can't import, a window says why, lists the rows involved, and says what to do next. Click **Copy** to copy the details, for example to send them to whoever made the file.

WinBidPro converts the file's lengths to the job's units when the file loads. A millimeters file works in an inch job, and an inch file works in a metric job.

## Measuring

![How bays, horizontals, knee walls, and a rake are measured](/img/elevations-file/measuring.svg)

The drawing shows the two elevations in [storefront.json](pathname:///schemas/elevations/examples/storefront.json).

- Every length is in the file's `units`: `inches` or `millimeters`. Write each length as a number, with decimals if needed, such as `120.5`. Feet-and-inch text such as `10'-0"` is not a number, so WinBidPro can't import that row.
- `width` and `height` are the rough opening.
- Bay widths are measured between vertical centerlines. The first bay runs from the left edge of the rough opening to the first centerline. The last bay runs from the last centerline to the right edge. The bays must add up to `width` within 1/16 inch (about 1.6 mm).
- A horizontal's `height` is the height of its centerline above the bottom of the rough opening. It must be below the elevation's `height`.
- A knee wall's `height` is the height of its top above the bottom of the rough opening. It must be below the elevation's `height`. The bays the knee wall lists sit on it.
- A rake's `leftHeight` and `rightHeight` are the heights of the top edge at the left and right edges of the rough opening. The higher one equals the elevation's `height`.
- Bays are numbered from 1 at the left. WinBidPro numbers panels the same way, so bay 2 in the file is panel 2 in WinBidPro.

## Field reference

Leave out any field you don't have. A field set to `null` counts as left out. Field names are case-sensitive, and WinBidPro ignores names it doesn't know, so a field spelled `Width` is ignored. Write numbers as JSON numbers, such as `48`, not as text, such as `"48"`.

### File

| Field | Required | Description |
|---|---|---|
| `format` | Yes | Always `"winbidpro-elevations"`. |
| `version` | Yes | The format version as text, such as `"1.0"`. Files that follow this page use `"1.0"`. See [Versions](#versions). |
| `units` | Yes | `"inches"` or `"millimeters"`. Applies to every length in the file. |
| `source` | No | The program that wrote the file, as an object with `name` and `version`. Each is text up to 100 characters. WinBidPro shows them when the file loads. |
| `elevations` | Yes | A list of 1 to 200 elevations. |
| `$schema` | No | The schema address, for editors. WinBidPro ignores it. |

### Elevation

| Field | Required | Description |
|---|---|---|
| `mark` | Yes | Up to 50 characters. Unique in the file, ignoring case, so `A` and `a` are the same mark. |
| `description` | No | Up to 200 characters. Becomes the elevation's description. |
| `quantity` | No | A whole number from 1 to 400. Default 1. |
| `width` | Yes | Rough opening width. Greater than 0. |
| `height` | Yes | Rough opening height. Greater than 0. With a rake, this is the higher side. |
| `panels` | No | The number of equal bays, from 1 to 200. Default 1. Leave it out when you send `bays`. If you send both, they must agree. |
| `bays` | No | A list of 1 to 200 bay widths from left to right, measured between vertical centerlines. They must add up to `width` within 1/16 inch. |
| `intermediateHorizontals` | No | The number of full-width horizontals, from 0 to 50. WinBidPro spaces them equally. Default 0. Use this or `horizontals`, not both. |
| `horizontals` | No | A list of up to 50 horizontals. See [Horizontal](#horizontal). |
| `kneeWalls` | No | A list of knee walls. See [Knee wall](#knee-wall). |
| `rake` | No | A straight sloped top across the full width. See [Rake](#rake). |

### Horizontal

| Field | Required | Description |
|---|---|---|
| `height` | Yes | Height of the horizontal's centerline above the bottom of the rough opening. Greater than 0 and below the elevation's `height`. |
| `bays` | No | The bays it crosses, such as `[1, 3]`. Leave it out to cross every bay. |

Two horizontals at the same height can't share a bay.

### Knee wall

| Field | Required | Description |
|---|---|---|
| `height` | Yes | Height of the top of the knee wall above the bottom of the rough opening. Greater than 0 and below the elevation's `height`. |
| `bays` | Yes | The bays that sit on this knee wall, such as `[2]`. |

A bay can sit on only one knee wall.

### Rake

| Field | Required | Description |
|---|---|---|
| `leftHeight` | Yes | Height of the top edge at the left edge of the rough opening. Greater than 0. |
| `rightHeight` | Yes | Height of the top edge at the right edge of the rough opening. Greater than 0. |

The higher of the two must equal the elevation's `height`, within 1/16 inch. The two can't be equal. For a flat top, leave `rake` out.

## When a file is refused

WinBidPro refuses the whole file, and loads nothing, when the file itself is wrong. The status box at the top of the window says why.

| Problem | Message in the status box |
|---|---|
| The file is not valid JSON. | Error parsing JSON file: followed by the reason and where reading stopped |
| The top level is not an object. | This file is not an elevations file. Its top level must be a JSON object. |
| `format` is missing or is not `"winbidpro-elevations"`. | "format" must be "winbidpro-elevations". |
| `version` is missing, is a number, or is not in the form `"1.0"`. | "version" must be text such as "1.0". |
| `version` is not 1.x, such as `"2.0"`. | This file is version 2.0. This version of WinBidPro reads version 1 elevations files. |
| `units` is missing, or is not `"inches"` or `"millimeters"`. | "units" must be "inches" or "millimeters". |
| `elevations` is missing or empty. | "elevations" must be a list with at least one elevation. |
| `elevations` has more than 200 entries. | This file has 201 elevations. An elevations file can have at most 200. |
| The file is larger than 2 MB. | This file is 2.4 MB. An elevations file can be at most 2 MB. |

### Problems in one elevation

Any other problem belongs to one elevation, and the file still loads. That row shows the reason in its Status column and can't be imported. The other rows import as usual. The status box counts the rows with problems, for example: Loaded 18 elevation(s). 16 cannot be imported. The Status column says why.

A row with more than one problem lists them all. Some messages you may see:

| Problem | Status column |
|---|---|
| No `mark` | "mark" is required. |
| The same mark twice, such as `DUP` and `dup` | Mark "DUP" is used 2 times in this file. |
| Bays that don't add up to the width | The bays add up to 143, but "width" is 144. |
| `panels` and `bays` disagree | "panels" is 2, but "bays" lists 3 widths. |
| A horizontal at or above the top | Horizontal 1: "height" must be below the elevation's "height". |
| A bay number that doesn't exist | Horizontal 1: bay numbers must be from 1 to 2. |
| Two horizontals at one height in the same bay | Two horizontals are at 40 in the same bay. |
| A bay on two knee walls | Bay 2 has more than one knee wall. |
| A rake whose higher side is not `height` | Rake: the higher of "leftHeight" and "rightHeight" must equal "height". |
| A rake with both sides equal | Rake: "leftHeight" and "rightHeight" are the same. Leave "rake" out for a flat top. |
| A quantity of 0 | "quantity" must be from 1 to 400. |
| A length written as text, such as `"48"` | "width" must be a number. |
| Both `horizontals` and `intermediateHorizontals` | Use "horizontals" or "intermediateHorizontals", not both. |

## Versions

`version` is text in the form major.minor. Files that follow this page use `"1.0"`.

- WinBidPro reads every 1.x file. A later 1.x version can only add optional fields, so a 1.0 file stays valid.
- A file with a newer 1.x number than WinBidPro knows still loads. WinBidPro skips what it doesn't know yet, and the status box says so, for example: This file is version 1.2. This version of WinBidPro reads version 1.0, so anything added after that was skipped. Update WinBidPro to import it.
- WinBidPro refuses any other major version, such as `"2.0"`. A change that would break existing files gets a new major version and a new schema address.

## Not in version 1.0

Version 1.0 does not carry:

- Doors and entrances
- Glass types for each lite
- Framing system, finish, or labor names
- Segmented radius tops and arcs
- Bottom rakes
- Tops with more than one slope
- CSV files

If your elevations need one of these, [contact GDS support](https://www.gdsestimating.com/support). Requests help decide what a later version adds.

## Schema and example files

The JSON Schema for version 1 is at [https://docs.winbidpro.com/schemas/elevations/v1.json](https://docs.winbidpro.com/schemas/elevations/v1.json). It uses JSON Schema draft 2020-12.

Add this line right after the opening `{` of your file:

```json
"$schema": "https://docs.winbidpro.com/schemas/elevations/v1.json",
```

Editors such as VS Code then check the file as you type and suggest field names. WinBidPro ignores `$schema`, so you can leave it in.

The schema checks required fields, types, and limits. It can't check rules that compare values, such as bays adding up to `width`, unique marks, or a rake matching `height`. WinBidPro checks those when the file loads.

Example files to download:

- [minimal.json](pathname:///schemas/elevations/examples/minimal.json): the Quick start file.
- [storefront.json](pathname:///schemas/elevations/examples/storefront.json): two storefront elevations with bays, horizontals, a knee wall, and a rake. The drawing under [Measuring](#measuring) shows them.
- [millimeters.json](pathname:///schemas/elevations/examples/millimeters.json): a curtain wall in millimeters, with equal panels and equally spaced horizontals.
