## Settings available

The operation for exporting an individual entity is defined under the operations section of the synchronization configuration with the `export_entity` key.

### `status`
Required, boolean

When set to `false` no individual entity exports will be executed.

### `create_entities`
Optional, boolean

Indicates whether new entities will be created on the remote resource when the entity mapping determines that there is no remote entity corresponding to an outgoing local entity. When set to `false` no new entities will be created and that will result in no action to be taken for outgoing entities that do not have a corresponding remote entity.

### `update_entities`
Optional, boolean

Indicate whether existing entities will be updated on the remote resource when the entity mapping determines that there is a remote entity corresponding to an outgoing remote entity. When set to `false` no existing entities will be updated and that will result in no action to be taken for outgoing entities that do have a corresponding remote entity.

### `queue`
Required, boolean

Whether or not to queue the export; currently, only queued exports are supported and this setting must be set to `true`.

## Features

When the `export_entity` operation is enabled, the Entity Synchronization module will detect when an entity that matches the `local_entity` type ID and bundle settings of the synchronization is created or updated. In that case, it will queue an export of the entity which will be picked up upon next cron run.
* If no fields defined in the field mapping of the synchronization have been updated, the entity will not be exported.
* If the remote changed field is one of the updated fields, we must be saving the entity as part of an import and the export will be canceled.

To export an entity outside of the queued exports managed by the Entity Synchronization module, use the export entity manager.

```
# Export the local user with ID `12`.
$user = \Drupal::service('entity_type.manager')->getStorage('user')->load(12);
$export_manager = \Drupal::service('entity_sync.export.entity_manager');
$export_manager->exportLocalEntity('user', $user);
```

## Examples

This is part of a synchronization that allows importing individual users from a remote resource.

```
# entity_sync.sync.user.yml
operations:
  import_entity:
    status: true
    create_entities: true
    update_entities: true # false would currently have no effect.
```