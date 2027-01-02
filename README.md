# VishwakarmaExtensions

MIT-licensed extensions repository for [Vishwakarma](https://github.com/ramshankerji/Vishwakarma).

## Scope & Repository Separation

- **Main Repository ([Vishwakarma](https://github.com/ramshankerji/Vishwakarma), GNU AGPL-3.0-or-later):** Only openly published specifications (such as DXF, IFC, PDF, DEXPI, and Vishwakarma's own open `.sync` specification) are developed and bundled as part of the main repository.
- **This Repository (`VishwakarmaExtensions`, MIT License):** Hosts interoperability extensions for proprietary file formats as well as exporter plugins for third-party commercial software (including plugins that publish 3D geometry to Vishwakarma's open `.sync` format).

Using the MIT License for this repository allows external developers, software vendors, and OEMs to contribute and maintain interoperability extensions without copyleft constraints on their plugins or adapters.

## Packaging & Distribution

- Extensions in this repository are **not** embedded or bundled in the main Vishwakarma binary or installer.
- This repository is tracked as a git submodule inside the main repository at `extensions/VishwakarmaExtensions` so that core and extension work can progress in parallel.
- In a future release, users will be able to download and install extensions from this repository independently through the Vishwakarma Extension Store.

## Contents

- `Interoperability-STD/` — Pure-Python `.std` structural model parser, steel section profile mapping, and Vishwakarma IPC worker.
- *(Planned)* `.sync` exporter plugins for external commercial software targeting Vishwakarma's open `.sync` specification (`extensions/Interoperability-SYNC/` in the main repository), along with additional proprietary format extensions.

## License

This repository is licensed under the [MIT License](LICENSE).

## Trademarks & Non-Affiliation

"Mission Vishwakarma", "Jantar", "Mantar", and associated logos are trademarks of Ram Shanker. AutoCAD® and DXF™ are trademarks or registered trademarks of Autodesk, Inc. STAAD® and STAAD.Pro® are registered trademarks of Bentley Systems, Incorporated. All other product names and trademarks are the property of their respective owners. Use of third-party names is solely for identification and interoperability and does not imply endorsement or affiliation.
