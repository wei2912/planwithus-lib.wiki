In `planwithus-lib`, course requirements are specified using the [YAML](https://yaml.org/) format and validated by schemas written in [JSON Schema](https://json-schema.org/).

While the following specification is meant to be exhaustive, it is likely that users will not require all of these constructs to build up their course requirements. Users are recommended to learn the syntax by referring to any of the [example files](https://github.com/wei2912/planwithus-lib/tree/main/examples) and looking at how similar courses are implemented. For further assistance, users are recommended to ask questions [on the Discussions forum](https://github.com/wei2912/planwithus-lib/discussions).

As with any YAML file, comments can be added to the files using the `#` symbol, which will cause `planwithus-lib` to ignore everything on the same line after the `#` symbol.

# Block

A **block** is used to express the metadata and logic of graduation requirements. In addition, blocks can be subdivided into multiple blocks which can be reused in other course combinations.

Blocks are currently organised into three categories, `primary` (referring to primary majors), `second` (referring to second majors) and `minor` (referring to minors), as represented by their folder hierarchy. Each `.yml` file contains a single block (known as a **top-level block**) which has an identifier corresponding to its filename (excluding the file extension `.yml`). For example, `cs-hons-2020.yml` contains a top-level block with identifier `cs-hons-2020`. Beyond their categories, folder names are ignored; the two files `primary/cs-hons-2020.yml` and `primary/cs-hons-2020/cs-hons-2020.yml` will represent a primary major with the same block identifier `cs-hons-2020`.

## Metadata Fields

### `name` (optional)

The `name` field is used to assign a name to a block, which is used in GUI. It can be used to store the name of the course or a specific section of its requirements.

Examples:
```
name: "Data Science and Analytics (Hons)" # course name
name: Level-1000 modules # human-readable identifier for child blocks
```

### `ay` (optional)

The `ay` field is used to indicate the academic year of the course. Its value should correspond to the calendar year of the first semester. For example, a block representing course requirements for the AY21/22 cohort onwards should have the `ay` field set to 2021.

It is only necessary to set the `ay` field for top-level blocks representing courses. All child blocks are taken to have the same `ay` as their parent block, unless specified otherwise.

Examples:
```
ay: 2020 # course requirements for the AY20/21 cohort
```

### `url` (optional)

The `url` field is used to provide a [URL](https://en.wikipedia.org/wiki/URL) that links to the relevant course requirements.

Examples:
```
url: https://www.science.nus.edu.sg/wp-content/uploads/2019/11/FacultyRequirements.pdf
```

### `info` (optional)

The `info` field is used to alert the user to any important information. This can be used in cases where the specified logic may not be sufficient to cover the entirety of a course's requirements.

Examples:
```
info: "Please refer to the URL to verify that you meet the Faculty Requirements. Take note that some modules might fall under multiple subject groups."
```

## Logic Fields

The logic of a block can be viewed in three distinct stages: `assign`, `match` and `satisfy`.

1. Each block begins with a list of modules, which may be all the modules listed on the planner (for top-level blocks), or a subset of these modules that have been filtered out by other blocks (for child blocks).
2. These modules are assigned to the specified blocks in the `assign` stage.
3. Remaining unassigned modules are passed to the `match` stage where matching modules are assigned to the current block.
4. Lastly, all assigned and matched modules are passed to the `satisfy` stage to ensure that the modules match a set of criteria.

Most blocks will have either an `assign` + `satisfy` stage or a `match` + `satisfy` stage. In most cases, course requirements can be specified in a straightforward manner using this three-stage logic flow.

### `assign` (optional)

The `assign` field can take either a string, representing a block identifier, or an array of block identifiers. Modules passed to the block are assigned to each of the specified blocks in the `assign` field from the first block to the last block, with every module assigned to at most one block.

Examples:
```
assign: ue # a single block with identifier "ue"
assign: [ulr-2015, 1k, 2k, 3k-4k, fos-2015, ue] # six blocks with priority
                                                # from "ulr-2015" to "ue"
```

### `match` (optional)

After the `assign` stage, the remaining modules are passed to the `match` stage which consists of a list of match rules. The `match` field can take either a single match rule or an array of match rules. By default, modules will be **matched** if they meet **any** of the specified match rules.

There are 5 types of match rules:

1. **Pattern match**: A pattern string that matches module names, e.g. `MA42xx*` which matches all MA-coded modules starting with "42" and with any suffix. All characters must be either a number or an uppercase letter, other than the special characters `x` (which represents any digit) and `*` (which is a wildcard that represents any string, including the empty string).
2. **Pattern match with info**: A `pattern` field assigned to a pattern string, along with an `info` field which alerts the user with the given string whenever the match rule is invoked.
3. **And match**: `and` field assigned to an array of match rules. For the match rule to be **matched**, **all** specified match rules must be **matched**.
4. **Or match**: `or` field assigned to an array of match rules. For the match rule to be **matched**, **at least one** of the specified match rules must be **matched**.
5. **Exclude match**: `exclude` field assigned to a match rule. This match rule removes all previously matched modules that match its specified match rule, regardless of whether its parent is an `and` or a `or` match rule.

Examples:
```
match:
  - and: # and match rule
    - or: [CS1010, CS1010S, CS1010X] # or match rule, taking in an array of pattern match rules
    - DSA1101 # pattern match rule
  - or: # or match rule
    - CS2103 # pattern match rule
    # pattern match rule with info
    - pattern: CS2103T
      info: "Students taking CS2103T Software Engineering must take CS2101 Effective Communication for Computing Professionals in the same semester."
  - exclude: "MA23xx*" # exclude match rule
                       # this removes all modules matched by the previous rules that match "MA23xx"
```

### `satisfy` (optional)

Lastly, the `satisfy` stage takes all modules that were assigned in the `assign` stage or matched in the `match` stage and passes them to a list of satisfy rules. The `satisfy` field can take either a single satisfy rule or an array of satisfy rules. By default, a block with no `satisfy` rules is taken to be **satisfied** and a block with multiple `satisfy` rules must satisfy all of the rules.

There are 5 types of satisfy rules:
1. **Block ID satisfy**: A string representing a block identifier. For this rule to be **satisfied**, the specified block must be **satisfied** by the list of modules passed to it.
2. **Block ID satisfy with info**: `blockId` field assigned to a block identifier, along with an `info` field which alerts the user with the given string whenever the satisfy rule is invoked.
3. **MC satisfy**: A number or a string representing an "at least/most" inequality with a positive integer (e.g. `">=32"` or `"<=32"`). For this rule to be satisfied, the total number of MCs must satisfy the (in)equality.
4. **And satisfy**: `and` field assigned to an array of satisfy rules. For the satisfy rule to be **satisfied**, **all** specified satisfy rules must be **satisfied**.
5. **Or satisfy**: `or` field assigned to an array of satisfy rules. For the satisfy rule to be **satisfied**, **at least one** of the specified satisfy rules must be **satisfied**.

Examples:
```
satisfy:
  - 4k-above # block ID satisfy rule
  - or: # or satisfy rule, with an array of satisfy rules
      - cs-hons-2020-alg/prim-match # block ID satisfy rule
      # block ID satisfy rule with info
      - blockId: cs-hons-2020-ai/prim-match
        info: "Looks like you're doing the AI focus area..."
  - mc: ">=12" # MC satisfy rule
```

## Child blocks

Blocks can contain other blocks, which can be constructed in a similar fashion to the top-level block.