# Creating a definition
Definition files are split into two types: platform definitions and model definitions. Platform definitions are generic to a platform and apply to all models (firmware versions). Model definitions are children to a platform definition and specify table and axis locations. They also specify memory identifiers for identifying a specific firmware version. Definitions are written using [yaml](https://yaml.org/).

# Layout
The definition files are stored in the following locations:

| Platform | Location                                    |
| -------- | ------------------------------------------- |
| Windows  | `%AppData%\LibreTuner\definitions`          |
| Linux    | `$HOME/.local/share/Libretuner/definitions` |


Each platform has a directory containing the platform definition and model definitions. The platform definition is always named `main.yaml` and model definitions can be anything else. For example:
```
definitions
|- mazdaspeed6
  |- main.yaml
  |- l38k.yaml
  |- model2.yaml
```

# Platform definitions
Platform definitions must contain a name, id, and ROM size:
```yaml
name: "Mazdaspeed 6"
id: "mazdaspeed6"
romsize: 1048576
```
The name is displayed to the user and `id` is used as an internal identifier. `id` can be anything as long as it is not the same as another definition, but the following guidelines are recommended:

* It should contain only lowercase characters
* It should not contain spaces

## Required fields
The following fields are required for downloading, reprogramming, diagnostics, and datalogging:

```yaml
baudrate: 500000
```

`baudrate` is used for CAN connections.

## Fields required for downloading and reprogramming
```yaml
transfer:
  flashmode: "..."
  downloadmode: "..."
  key: "..."
  serverid: 0x7E0
```

Supported flash modes:
* `MazdaT1`

Supported download modes:
* `Mazda23`

`key` is used for authentication and may not be required for some platforms.
`serverid` is the CAN id used. This is generally 0x7E0 for ECUs.

## Fields required for reprogramming

The region of memory that is flashed is specified by:

```yaml
flashregion:
  offset: 0x8000
  size: 0xF8000
```

## Fields required for diagnostics and logging
```yaml
logmode: "uds"
```

Supported log modes:
* `uds`

## Fields required for editing
```yaml
endianess: "string"
```

`endianness` must be either `big` or `little`.

# Creating tables

Tables are stored in a `table` map indexed by unique table ids:

```yaml
tables:
  0:
    ...
```

## Required fields
```yaml
tables:
  0:
    name: "string"
    description: "string"
    category: "string"
    datatype: "string"
    width: number
```

`datatype` specifies the format data is stored in a table

Supported datatype:
* `float` - 32 bit floating point
* `uint8` - unsigned 8 bit integer
* `uint16` - unsigned 16 bit integer
* `uint32` - unsigned 32 bit integer
* `int8` - signed 8 bit integer
* `int16` - signed 16 bit integer
* `int32` - signed 32 bit integer

## Optional fields
```yaml
tables:
  0:
    height: number    # Defaults to 1
    axisx: "identifier"
    axisy: "identifier"
    axisx_label: "Label"
    axisy_label: "Label"
    scale: number
    storeddatatype: "datatype"
    minimum: number
    maximum: number
```

`scale` is used to scale a value in the editor. The inverse scale is applied when saving.

`storeddatatype` is used if the format on disk is different than the format displayed in the editor. This defaults to `datatype`. This is useful if the stored type is an integer but you want to apply a scale and use `float` as `datatype` for the editor.

`axisx` and `axisy` must match the identifier of an axis specified in the `axis` section.


# Creating axes

Axes are stored in an `axes` array with the following required fields:

```yaml
axes:
  - id: "axis_id"
    type: "type"
    name: "Name"
```

Supported types:
* memory - Used for pulling an axis from the ROM
* linear - Used for creating a linear axis with a `minimum` and `increment`

## Required fields for `memory`

```yaml
axes:
  - id: "axis_id"
    type: "memory"
    datatype: "type"
    size: number
```

The supported `datatype` fields are listed in the previous section.

## Required fields for `linear`

```yaml
axes:
  - id: "axis_id"
    type: "linear"
    minimum: number
    increment: number
```

`minimum` is the axis data at index `0` and increment is added to `minimum` for each index. The data point is calculated using `minimum + (index * increment)` where `index` starts at 0.

# Adding PIDs

PIDs describe sensor readings and other parameters used for datalogging. 

They are stored in a `pids` array and have a unique id.

## Required fields

```yaml
pids:
  - id: 0
    name: "string"
    description: "..."
    code: 5
    unit: "unit"
    formula: "a - 40"
```

`code` is used for querying the PID. For UDS, this is the id queried using [service 1](https://en.wikipedia.org/wiki/OBD-II_PIDs#Service_01). 

Supported `unit`s:
* temp_celsius

`formula` is used to translate response bytes to a human-readable number. Depending on how many bytes are in the response, `a`, `b`, and `c` are available as variables, representing bytes 1, 2, and 3 of the response respectively.

