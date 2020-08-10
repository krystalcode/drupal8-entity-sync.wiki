## Settings available

The field mapping defines which fields of a local entity will be mapped to which fields/properties of a remote resource. It is a list of mappings with the following settings.

### `machine_name`
Required

The machine name of the Drupal field.

### `remote_name`
Required

The name of the corresponding field in the remote resource.

### `import`
Optional

Defines whether the field should be taken into account when running import. Sub-properties available:
* `status`: boolean, set to `false` to disable the field for imports.
* `callback`: a custom callback that will convert the remote entity field to the format required by the local entity field. Sub-properties:
  * `callable`: The callable (function or static method) to be called.
  * `parameters`: An (optional) array of parameters that will be passed to the callback.

### `export`
Optional

Defines whether the field should be taken into account when running exports. Sub-properties available:
* `status`: boolean, set to `false` to disable the field for exports.
* `callback`: a custom callback that will convert the local entity field to the format required by the remote entity field. Sub-properties:
  * `callable`: The callable (function or static method) to be called.
  * `parameters`: An (optional) array of parameters that will be passed to the callback.

## Examples

This example is part of a synchronization that imports/exports users.

```
field_mapping:
  # Field that is imported and exported; no special value conversion needed.
  -
    machine_name: field_first_name
    remote_name: firstName
  # Field that is imported but not exported when it is changed locally.
  -
    machine_name: field_last_name
    remote_name: lastName
    export:
      status: false
  # Field that requires custom value conversion.
  -
    machine_name: field_address
    remote_name: address
    import:
      callback:
        callable: '\Drupal\my_module\EntitySync\FieldMapping\ImportHandler::addressToAddress'
    export:
      callback:
        callable: '\Drupal\my_module\EntitySync\FieldMapping\ExportHandler::addressToAddress'
```