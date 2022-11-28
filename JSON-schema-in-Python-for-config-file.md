Used in TileCloud-chain and C2cciutils for the config files.

A JSON schema is what does his name say, it's the description of the schema of a JSON (or in our case a YAML) file.

## Visual Studio Code inline documentation

In Visual Studio Code we can add in the file header:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/camptocamp/c2cciutils/master/c2cciutils/schema.json
```

To get inline documentation:

![image](https://user-images.githubusercontent.com/353872/203600273-18336b69-f943-4152-8a61-c38901377c9b.png)

## Get the types (with validation)

With the project https://github.com/camptocamp/jsonschema-gentypes/ we can generate python types that we can use in the Python code:

schema:
```json
{
  "$schema": "http://json-schema.org/draft-07/schema",
  "$id": "https://raw.githubusercontent.com/camptocamp/tilecloud-chain/master/tilecloud_chain/schema.json",
  "type": "object",
  "title": "configuration",
  "description": "Application configuration file",
  "additionalProperties": false,
  "properties": {
    "checks": {
      "title": "Checks",
      "description": "The checkers configurations",
      "type": "object",
      "default": {
        "black": {
          "arguments": ["--check"]
        }
      },
      "properties": {
        "black": {
          "title": "Arguments",
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    }
  }
}
```

```python
import jsonschema_gentypes.validate
import json
import ruamel.yaml
from app import schema

yaml = ruamel.yaml.YAML()
with open("config.yaml") as config_file:
    raw_data: Dict[str, Any] = cast(Dict[str, Any], yaml.load(config_file))
schema_data = pkgutil.get_data("app", "schema.json")
errors, data_ = jsonschema_gentypes.validate.validate(
    "config.yaml", cast(Dict[str, Any], json.loads(schema_data)
)

if errors:
    print("\n".join(errors))
    exit(1)

data: schema.ApplicationsConfiguration = cast(schema.ApplicationsConfiguration, data)

checks: schema.Checks = data.get("checks", schema.CHECKS_DEFAULT)
```

Use internally: https://pypi.org/project/jsonschema/

The `jsonschema_gentypes.validation` do a validation with the `jsonschema` package ad add:
- Automatically select the validator (draft-07, ...)
- Better error formatting if we use `ruamel` to open the file.
- Inject the default (usually not recommended)

## Get the documentation

With https://github.com/sbrunner/jsonschema2md2, fork of https://pypi.org/project/jsonschema2md/ we can generate documentation in Markdown:

=>

### Configuration

_Application configuration file_

#### Properties

- **`checks`** _(object)_: The checkers configurations. Default: `{"black": {"arguments": ["--check"]}}`.
  - **`black`** _(array)_
    - **Items** _(string)_

## Conclusion

We have full needs covered:
- Validation
- Typing
- Be able to use the default values
- IDE integration (Visual Studio Code)
