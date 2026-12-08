# Car Inventory Tracker

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6?logo=windows&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-6.11.2-41CD52?logo=qt&logoColor=white)
![SQLite](https://img.shields.io/badge/storage-SQLite-003B57?logo=sqlite&logoColor=white)
![Portable](https://img.shields.io/badge/install-none%20required-brightgreen)

A portable Windows desktop app for keeping a register of vehicles, their documents, and the borrower and financing terms attached to each unit. Fully offline: no installer, server, account, or internet connection.

> **Note:** this repository contains the built, ready-to-run application, not the source code.

## Features

- **Vehicle register**: entries identified by plate number and chassis / VIN
- **Document references**: vehicle photos and registration document image
- **Borrower tracking**: name, contact number, and due date per unit
- **Financing terms**: downpayment, total contract value, contract length, and monthly payment
- **Fast lookup**: database indexed by plate number and borrower name
- **Local storage**: a single SQLite file on your machine

## Getting Started

**Requirements:** Windows 10 or 11 (64-bit). The Qt runtime is bundled.

1. Clone the repository or download it as a ZIP (**Code → Download ZIP**) and extract it.
2. Keep the folder intact. `CarInventory.exe` needs the DLLs and plugin folders beside it.
3. Run **`CarInventory.exe`**.

On first launch, the app creates `car_inventory.db` next to the executable and sets up its tables automatically.

## Data

Everything is stored in `car_inventory.db`, a SQLite file beside the executable.

**Backup:** close the app and copy `car_inventory.db`. The file is machine-local and excluded from version control, so each copy of the app starts with its own records.

### Schema: `vehicles`

| Column             | Type    | Description                         |
| ------------------ | ------- | ----------------------------------- |
| `id`               | INTEGER | Primary key (auto-increment)        |
| `plate_no`         | TEXT    | Plate number (required, indexed)    |
| `chassis_vin`      | TEXT    | Chassis / VIN                       |
| `vehicle_images`   | TEXT    | Reference to vehicle photo(s)       |
| `reg_image`        | TEXT    | Reference to registration image     |
| `borrower_name`    | TEXT    | Borrower's name (indexed)           |
| `borrower_contact` | TEXT    | Borrower's contact number           |
| `due_date`         | TEXT    | Due date for the unit               |
| `downpayment`      | REAL    | Downpayment amount                  |
| `total_value`      | REAL    | Total contract value                |
| `contract_months`  | INTEGER | Contract length in months           |
| `monthly_payment`  | REAL    | Monthly payment amount              |

## Repository Layout

```
CarInventory-App/
├── CarInventory.exe          # the application
├── car_inventory.db          # local database (created on first run, not tracked)
├── Qt6*.dll                  # Qt 6.11.2 runtime (Core, Gui, Network, Sql, Svg, Widgets)
├── libgcc_s_seh-1.dll        # MinGW runtime
├── libstdc++-6.dll
├── libwinpthread-1.dll
├── platforms/                # Qt platform plugin (qwindows)
├── sqldrivers/               # SQLite driver (qsqlite)
├── imageformats/             # JPEG, GIF, ICO, SVG support
├── iconengines/              # SVG icon engine
├── styles/                   # Modern Windows widget style
├── tls/                      # TLS backends
├── networkinformation/       # Network information backend
└── generic/                  # Touch input plugin
```

## Building

The source project is not part of this repository. The bundle was built with **Qt 6.11.2** (Widgets, Sql, Svg, Network) using MinGW and packaged with `windeployqt`. To produce an equivalent folder you need:

- Qt 6.11 with the Widgets, Sql, Svg, and Network modules and the QSQLITE driver
- A MinGW (or MSVC) toolchain matching your Qt build
- `windeployqt` to copy the runtime DLLs and plugins

## Third-Party Components

- **Qt 6.11.2**: LGPLv3. See the [LGPL obligations](https://www.qt.io/licensing/open-source-lgpl-obligations).
- **MinGW runtime libraries**: `libgcc_s_seh-1.dll`, `libstdc++-6.dll`, `libwinpthread-1.dll`

## License

No license file is included yet. Add a `LICENSE` file before distributing publicly if you want to grant others explicit usage rights.
