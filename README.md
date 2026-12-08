# Car Inventory Tracker

A portable Windows desktop application for keeping a register of vehicles together with the
documents linked to them and the borrower / financing terms attached to each unit.

This repository holds the **built, ready-to-run application** (no installer required) — not its
source code. Everything the program needs is bundled in this folder.

---

## Features

- **Vehicle register** — each entry is identified by its plate number and chassis / VIN.
- **Documents on record** — references to a vehicle photo set and to the registration document
  image are stored alongside each vehicle.
- **Borrower tracking** — borrower name and contact number, plus a due date for the unit.
- **Financing terms** — downpayment, total contract value, contract length in months and the
  monthly payment are kept per vehicle.
- **Fast lookup** — the database is indexed by plate number and by borrower name.
- **Local, offline storage** — everything lives in a single SQLite file on the user's machine;
  no server, account or internet connection is needed.

## Requirements

- Windows 10 or Windows 11 (64-bit)
- No other software needs to be installed — the Qt runtime is included

## Getting started

1. Download or clone this repository.
2. Keep the folder intact: `CarInventory.exe` needs the DLLs and the plugin folders that sit next
   to it.
3. Double-click **`CarInventory.exe`**.

On first launch the application creates `car_inventory.db` next to the executable and sets up its
tables automatically.

## Where the data lives

All records are kept in **`car_inventory.db`**, a SQLite database stored beside the executable.

| Table      | Purpose                                                        |
| ---------- | -------------------------------------------------------------- |
| `vehicles` | One row per vehicle with its documents and financing details    |

`vehicles` columns:

| Column             | Type    | Meaning                              |
| ------------------ | ------- | ------------------------------------ |
| `id`               | INTEGER | Primary key (auto-increment)         |
| `plate_no`         | TEXT    | Plate number (required, indexed)     |
| `chassis_vin`      | TEXT    | Chassis / VIN                        |
| `vehicle_images`   | TEXT    | Reference to the vehicle photo(s)    |
| `reg_image`        | TEXT    | Reference to the registration image  |
| `borrower_name`    | TEXT    | Borrower's name (indexed)            |
| `borrower_contact` | TEXT    | Borrower's contact number            |
| `due_date`         | TEXT    | Due date for the unit                |
| `downpayment`      | REAL    | Downpayment amount                   |
| `total_value`      | REAL    | Total contract value                 |
| `contract_months`  | INTEGER | Contract length in months            |
| `monthly_payment`  | REAL    | Monthly payment amount               |

**Backups:** close the application and copy `car_inventory.db`. This file is machine-local data and
is deliberately excluded from version control, so each copy of the app starts with its own records.

## Repository layout

```
CarInventory-App/
├── CarInventory.exe          # the application
├── car_inventory.db          # local database (created on first run, not tracked)
├── Qt6Core.dll               # Qt 6.11.2 runtime
├── Qt6Gui.dll
├── Qt6Network.dll
├── Qt6Sql.dll
├── Qt6Svg.dll
├── Qt6Widgets.dll
├── libgcc_s_seh-1.dll        # MinGW runtime
├── libstdc++-6.dll
├── libwinpthread-1.dll
├── platforms/                # Qt platform plugin (qwindows)
├── sqldrivers/               # SQLite database driver (qsqlite)
├── imageformats/             # JPEG, GIF, ICO and SVG image support
├── iconengines/              # SVG icon engine
├── styles/                   # Modern Windows widget style
├── tls/                      # TLS backends
├── networkinformation/       # Network information backend
└── generic/                  # Touch input plugin
```

## Building from source

The source project is not part of this repository. The bundle was built with **Qt 6.11.2
(Widgets, Sql, Svg, Network)** using the MinGW toolchain, and the deployable folder was assembled
with `windeployqt`. To rebuild an equivalent folder you need:

- Qt 6.11 with the Widgets, Sql, Svg and Network modules, plus the QSQLITE driver
- A MinGW (or MSVC) toolchain matching that Qt build
- `windeployqt` to copy the runtime DLLs and the plugin folders listed above

## Third-party components

- **Qt 6.11.2** — licensed under the LGPLv3; see <https://www.qt.io/licensing/open-source-lgpl-obligations>.
- **MinGW runtime libraries** (`libgcc_s_seh-1.dll`, `libstdc++-6.dll`, `libwinpthread-1.dll`).

## License

No license file is included yet. Add a `LICENSE` file before distributing this publicly if you want
to grant others explicit rights to use it.
