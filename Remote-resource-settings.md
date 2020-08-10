## Settings available
The following options are available for the `remote_resource` section of a synchronization configuration.

### `id_field`
Optional, required when using the default entity mapping

The name of the field/property on the remote entity object that holds its primary remote ID. It is used by the default entity mapping mechanism to determine which local entity corresponds to the given remote entity when importing remote changes or exporting local changes.

### `changed_field`
Optional, required when importing a list of recently created or updated entities

Information about the field/property on the remote entity that holds the time that the remote entity was last updated. It contains two sub-properties.
* `name`: the name of the field/property.
* `format`: supported values:
  * `timestamp`: indicates that the value of the field/property is in Unix-timestamp format.
  * `string`: indicates that the value of the field/property is in any text format supported by PHP's `strtotime`.

### `client`
Required

Information about the client that will be used to communicate with the remote resource. Sub-properties:
* `type`: Only supported value currently is `service`, indicating a Drupal service.
* `service`: The name of the Drupal service that provides the client.

## Examples

This example is part of a synchronization that imports/exports users.

```
# entity_sync.sync.user.yml
# Optional informational properties that currently do not have any effect.
provider_id: external_erp
name: User
# Supported properties.
id_field: userId
changed_field:
  name: lastUpdated
  format: string
client:
  type: service
  service: my_module.entity_sync_client.user
```