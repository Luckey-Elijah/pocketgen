# `pocketgen`

> Generate type-safe dart code models for your pocketbase project.

## Usage

1. Install

  ```sh
  dart pub global activate pocketgen
  ```
2. Start `pocketbase`
3. Download the collections definitions (usually from http://127.0.0.1:8090/_/#/settings/export-collections)
4. Run `pocketgen` with your input and output
  ```sh
  pocketgen -i pb_schema.json -o lib/models
  ```
