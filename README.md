<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/senzing-logo-dark-theme.png">
    <img src="assets/senzing-logo-light-theme.png" alt="Senzing" width="240">
  </picture>
</p>

<h1 align="center">mapper-icij</h1>

<img src="assets/ember-rule.svg" alt="" width="100%" height="4">

## Overview

The [icij_mapper.py] Python script converts the ICIJ Offshore Leaks database to JSON records ready to load into the
SENZING® SDK.

The database includes the ...

- Panama Papers
- Paradise Papers
- Bahamas Leaks
- Offshore Leaks
- Pandora Papers

_In May 2022 ICIJ changed the format of the files. This mapper reads that format, which the current download still
uses: it was last run on the release generated 2026-09-09._

_A file mapped from the 2022 data by an earlier version of this mapper is available here: [icij_2022.json.zip]. It
predates the record shape described in [Output format] below, so re-run the mapper for current output. Either way,
add the configuration first, as documented below._

Usage:

```console
python icij_mapper.py --help
usage: icij_mapper.py [-h] [-i INPUT_PATH] [-o OUTPUT_FILE] [-l LOG_FILE]
                      [-d DATABASE_FILE] [-a]

options:
  -h, --help            show this help message and exit
  -i INPUT_PATH, --input_path INPUT_PATH
                        path to the downloaded ICIJ csv files
  -o OUTPUT_FILE, --output_file OUTPUT_FILE
                        path and file name for the json output
  -l LOG_FILE, --log_file LOG_FILE
                        optional statistics filename (json format)
  -d DATABASE_FILE, --database_file DATABASE_FILE
                        optional sqlite work database to create (default: a
                        temporary one next to the output file)
  -a, --include_address_nodes
                        include address nodes
```

## Contents

1. [Prerequisites]
2. [Installation]
3. [Configuring the Senzing SDK]
4. [Running the mapper]
5. [Output format]
6. [Loading the records]
7. [Running the tests]

### Prerequisites

- Python 3.11 or higher
- Senzing SDK v4 (the configuration below was verified on Senzing SDK 4.4.3)
- pandas, installed with the mapper (see [Installation])
- [Senzing/mapper-base]

### Installation

Place the following files in a directory of your choice ...

- [icij_mapper.py]
- [icij_config_updates.g2c]

The mapper needs the mapper-base project referenced above, so place both in a common directory structure like so ...

```console
/senzing/mappers/mapper-base
/senzing/mappers/mapper-icij         <--
```

Install the runtime dependency (pandas) from this directory and set the PYTHONPATH to the `src` directory of
mapper-base, where `base_mapper.py` lives (assuming the directory structure above) ...

```console
python -m pip install .
export PYTHONPATH=$PYTHONPATH:/senzing/mappers/mapper-base/src
```

### Configuring the Senzing SDK

_Note:_ This only needs to be done once. You may want to add these configuration updates to a master configuration
file for all your data sources.

Loading ICIJ data requires registering the ICIJ data source and the two relationship date attributes the mapper writes
on each relationship (REL_POINTER_FROM_DATE and REL_POINTER_THRU_DATE). The default REL_POINTER feature has no date
elements, so the file first creates the USED_FROM_DT and USED_THRU_DT elements and attaches them to REL_POINTER. This
configuration is in the [icij_config_updates.g2c] file (verified on Senzing SDK 4.4.3). To apply it, from your
project directory ...

```console
sz_configtool -f <path-to-file>/icij_config_updates.g2c
```

sz_configtool does not save when a command fails, so on a configuration that already has any of these settings (for
example the ICIJ data source), remove those lines first.

### Running the mapper

Download the raw files from: [https://offshoreleaks.icij.org/pages/database]

![download page]

All the data sets are in one zip file, _currently_ named **full-oldb.LATEST.zip**, containing the files listed below:

- nodes-entities.csv
- nodes-intermediaries.csv
- nodes-officers.csv
- nodes-addresses.csv
- nodes-others.csv
- relationships.csv

Unzip the files to a directory of your choice. _(In the example below the csv files were unzipped to
/senzing/mappers/mapper-icij/input.)_

The mapper reads all the files and creates one output file. Example usage:

```console
python icij_mapper.py -i /senzing/mappers/mapper-icij/input -o /senzing/mappers/mapper-icij/output/icij.jsonl
```

- Add `-l` / `--log_file` to write a mapping statistics file.
- The mapper loads the csv files into a temporary sqlite work database next to the output file and removes it when
  done. Add `-d` / `--database_file` to create it at a path of your choice and keep it; a file already at that path
  is replaced. The input folder is never written to.
- Add `-a` / `--include_address_nodes` to also write each address node as a record of its own, with a relationship
  from every node that points to it. _Addresses are mapped onto the nodes that point to them either way._

On the release generated 2026-09-09 the mapper writes about 1.6 million records (about 400,000 more with `-a`) in
about a minute.

### Output format

Each record follows the recommended shape of the Senzing Entity Specification: DATA_SOURCE (`ICIJ`), RECORD_ID and
scalar payload (ICIJ_SOURCE, NODE_TYPE, Jurisdiction, Status, COMPANY_TYPE, INCORPORATED, INACTIVATED, STRUCK_OFF and
NOTES) at the root; every feature is one object in the FEATURES list:

- RECORD_TYPE: PERSON for officers whose name is not a company name, ADDRESS for address nodes (with `-a`) and
  ORGANIZATION for everything else (entities, intermediaries, organization officers and the nodes in
  nodes-others.csv)
- the PRIMARY name (NAME_FULL for a person, NAME_ORG for an organization); blank names are left out
- each address, from the node itself and from every address node it points to
- each COUNTRY_OF_ASSOCIATION
- for a person, a GROUP_ASSOCIATION_ORG_NAME for each entity it points to
- a REL_ANCHOR on the node id (domain `ICIJ_ID`)
- one REL_POINTER per relationship to another node, with the ICIJ link as REL_POINTER_ROLE and its start and end
  dates as REL_POINTER_FROM_DATE and REL_POINTER_THRU_DATE. REL_POINTER_KEY is a string, like the REL_ANCHOR_KEY it
  points at. Relationships to address nodes are only written with `-a`, when the address nodes are records too.

```json
{
  "DATA_SOURCE": "ICIJ",
  "RECORD_ID": "300",
  "ICIJ_SOURCE": "Offshore Leaks",
  "NODE_TYPE": "OFFICER",
  "FEATURES": [
    {"RECORD_TYPE": "PERSON"},
    {"NAME_TYPE": "PRIMARY", "NAME_FULL": "John Example"},
    {"COUNTRY_OF_ASSOCIATION": "GBR"},
    {"REL_ANCHOR_DOMAIN": "ICIJ_ID", "REL_ANCHOR_KEY": "300"},
    {"GROUP_ASSOCIATION_ORG_NAME": "ACME HOLDINGS LIMITED"},
    {
      "REL_POINTER_DOMAIN": "ICIJ_ID",
      "REL_POINTER_KEY": "100",
      "REL_POINTER_ROLE": "shareholder of",
      "REL_POINTER_FROM_DATE": "2001-01-01",
      "REL_POINTER_THRU_DATE": "2005-01-01"
    }
  ]
}
```

A node id that appears in more than one node file (the same real entity listed, for example, as both an intermediary
and an officer) is written once per file: the first as RECORD_ID `<node id>`, the others as `<node id>-<n>`. All of
them anchor on the bare node id, which is what the relationships point to.

### Loading the records

With the Senzing SDK v4 tools, from your project directory ...

```console
sz_file_loader -f /senzing/mappers/mapper-icij/output/icij.jsonl
```

Before Senzing SDK v4 the loader was `G2Loader.py -f`.

### Running the tests

The tests run the mapper end to end over small ICIJ-format csv files. They need the test dependencies and the `src`
directory of mapper-base:

```console
python -m pip install --group test .
MAPPER_BASE_PATH=/senzing/mappers/mapper-base/src python -m pytest tests
```

CI runs them on Python 3.11, 3.12 and 3.13 against a pinned commit of [Senzing/mapper-base].

[Configuring the Senzing SDK]: #configuring-the-senzing-sdk
[download page]: images/download_page.jpg
[https://offshoreleaks.icij.org/pages/database]: https://offshoreleaks.icij.org/pages/database
[icij_2022.json.zip]: https://public-read-access.s3.amazonaws.com/mapped-data-sets/icij-offshore-leaks/icij_2022.json.zip
[icij_config_updates.g2c]: src/icij_config_updates.g2c
[icij_mapper.py]: src/icij_mapper.py
[Installation]: #installation
[Loading the records]: #loading-the-records
[Output format]: #output-format
[Prerequisites]: #prerequisites
[Running the mapper]: #running-the-mapper
[Running the tests]: #running-the-tests
[Senzing/mapper-base]: https://github.com/Senzing/mapper-base
