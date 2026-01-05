# Kaleido CSV Importer Technical Documentation

## Overview
The file `kaleido_csv_importer.py` is used to import CSV format roast profile data from Kaleido roasting equipment into the Artisan software.

## Features

### 1. Data Parsing
- Parses the multi-section structure of Kaleido CSV files ([{DATA}], [{EVENT}], [{CookDate}], etc.)
- Supports parsing basic information such as roast date, time, comments, and preheat temperature
- Extracts roast data (time axis, Environment Temperature ET, Bean Temperature BT, Rate of Rise RoR)

### 2. Event Mapping
- Maps Kaleido-specific events to Artisan time indices:
  - StartBeansIn -> CHARGE (timeindex[0])
  - TurntoYellow -> DRY END (timeindex[1])
  - 1stBoomStart -> FC START (timeindex[2])
  - 1stBoomEnd -> FC END (timeindex[3])
  - 2ndBoomStart -> SC START (timeindex[4])
  - 2ndBoomEnd -> SC END (timeindex[5])
  - BeansColdDown -> DROP (timeindex[6])

### 3. Control Event Handling
- SM (Fan/Air) -> Mapped to Artisan's Fan (index 0)
- RL (Rotation) -> Mapped to Artisan's Drum (index 1)
- HP (Heat Power) -> Mapped to Artisan's Burner (index 3)

### 4. Extra Device Data
- SM (Fan/Air) -> Fan %
- RL (Rotation) -> Drum %
- HP (Heat Power) -> Burner %
- SV (Set Value) -> Set Value

## Special Processing

### 1. RoR (Rate of Rise) Processing
- RoR is a derivative of temperature, no unit conversion is performed
- Using original RoR values from Kaleido CSV files directly

### 2. Parameters Not Displayed in Roast Properties Data
- HPM (Manual/Auto mode) - Kaleido machine mode, not displayed in Roast Properties Data
- PS (Status) - Kaleido machine specific, not displayed in Roast Properties Data

### 3. Sampling Interval
- Set sampling interval to 1.5 seconds to match the actual sampling frequency of Kaleido CSV data

## Data Mapping

### Event Type System
Artisan event type system:
- Index 0: Fan
- Index 1: Drum
- Index 2: Damper (reserved label, but Kaleido doesn't use)
- Index 3: Burner
- Index 4: '--' (Special events/annotations)

Kaleido mapping:
- SM (Fan/Air) -> Fan (0)
- RL (Rotation) -> Drum (1)
- HP (Heat Power) -> Burner (3)

## Dependencies
- Depends on utility functions from `artisanlib.util` module
- Depends on `ProfileData` type from `artisanlib.atypes` module

## Usage
This file is called by the `importKaleidoCSV` method in `main.py` to process the import of Kaleido CSV files.

## Notes
- The file does not include RoR unit conversion (since RoR is a derivative of temperature)
- Only SM, RL, HP, and SV parameters are displayed in Roast Properties Data
- HPM and PS parameters are not displayed in Roast Properties Data