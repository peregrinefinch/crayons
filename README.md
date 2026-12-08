# Crayons

[![Package Version](https://img.shields.io/hexpm/v/crayons?style=for-the-badge&color=75618E)](https://hex.pm/packages/crayons)
[![Hex Docs](https://img.shields.io/website?url=https%3A%2F%2Fcrayons.hexdocs.pm%2F&style=for-the-badge&label=hex&up_message=docs&up_color=FF891F&down_message=not%20found&down_color=lightgrey)](https://crayons.hexdocs.pm/)
[![Tests](https://img.shields.io/github/actions/workflow/status/peregrinefinch/crayons/test.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/peregrinefinch/crayons/actions/workflows/test.yml)

Terminal colours for Pooka. Crayons builds styles from the sixteen basic
colours, the 256 indexed ones or 24-bit colour, with bold, underline and
the other attributes. It colours output only when it should: on a
terminal, unless `NO_COLOR` or `TERM=dumb` says no, or when `FORCE_COLOR`
says yes.

## Installation

```sh
pooka add crayons
```

## Usage

```pooka
module main

import crayons
import pooka/io

main() {
  let warning = crayons.style() |> crayons.bold |> crayons.foreground(crayons.yellow())
  io.println(crayons.paint("careful", warning))
  let assert Ok(orange) = crayons.hex("#ff6a00")
  io.println(crayons.colour("ready", orange))
}
```

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE).
