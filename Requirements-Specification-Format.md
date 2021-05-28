In `planwithus-lib`, course requirements are specified using the [YAML](https://yaml.org/) format and validated by schemas written in [JSON Schema](https://json-schema.org/). While it is not necessary to learn YAML in order to edit the course requirements, it would be useful to study the syntax of existing course requirements by referring to any of the [example files](https://github.com/wei2912/planwithus-lib/tree/main/examples).

# Block

A **block** is used to express the metadata and logic of graduation requirements. In addition, blocks can be subdivided into multiple blocks which can be reused in other course combinations.

Each `.yml` file contains a single block which has an identifier corresponding to its filename (excluding the file extension `.yml`). For example, `cs-hons-2020.yml` contains a block with identifier `cs-hons-2020`.

For the schema of a block, please refer to https://github.com/wei2912/planwithus-lib/blob/main/src/block/index.ts#L87-L117. Examples of blocks are available in https://github.com/wei2912/planwithus-lib/tree/main/examples.

## Metadata Properties

### `name` (optional)

The `name` field is used to assign a name to a block, which is used in GUI. It can be used to store the name of the course or a specific section of its requirements.

### `ay` (optional)

The `ay` field is used to indicate the academic year of the course. Its value should correspond to the calendar year of the first semester. For example, a block representing course requirements for the AY21/22 cohort onwards should have the `ay` field set to 2021.

It is only necessary to set the `ay` field for the block representing the course. All child blocks are taken to have the same `ay` as their parent block, unless specified otherwise.