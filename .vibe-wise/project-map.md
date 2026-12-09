# Project Map

## Purpose

The repository contains a UAV route simulator with a local desktop application for editing maps and scenarios and viewing simulation results (`README.md`, `docs/mission-control.md`).

## Requirements

The learner selected an existing repository and wants a mix of task-specific learning and system context. The first task is pending.

## Components

- `python/main.py` and `python/uav_routing/__main__.py` provide the Python entry point and command dispatch.
- `python/uav_routing/gui/mission_control.py` provides the PyQt5 desktop application and displays results with Matplotlib. `python/uav_routing/scenarios/model.py` handles scenario data and validation.
- `src/main.cpp` is the C++ program entry point. `src/io/` handles file import and export.
- `python/uav_routing/maps/osm_importer.py` imports geospatial data. `python/uav_routing/visualization/` contains standalone viewers.

## Main Flow

Python desktop editor → local JSON scenario → C++ simulation process → local JSON results → Python viewer.

## Data and Trust Boundaries

- Maps, scenarios, and run results are stored as files under `data/`.
- The optional map importer reads public geospatial data from OpenStreetMap and Poland’s Geoportal. The Python README documents a local cache for imports.

## Build and Deployment

- `CMakeLists.txt` defines the C++20 build, the `nlohmann_json` dependency, and a CTest importer test.
- `python/requirements/base.txt` lists the desktop and visualization dependencies. `python/requirements/map-import.txt` lists the optional GIS dependencies. `python/README.md` documents Python setup and test commands.
- The documentation describes a local desktop and command-line workflow. Hosted deployment was not verified.

## Unknowns

- The first task is pending.
