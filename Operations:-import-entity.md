## Settings available

The operation for importing an individual entity is defined under the operations section of the synchronization configuration with the `import_entity` key.

### `status`
Required, boolean

When set to `false` no individual entity imports will be executed.

### `create_entities`
Optional, boolean

Indicates whether new entities will be created when the entity mapping determines that there is no local entity corresponding to an incoming remote entity. When set to `false` no new entities will be created and that will result in no action to be taken for incoming entities that do not have a corresponding local entity.

### `update_entities`
Optional, boolean

Currently not implemented; will be used to indicate whether existing entities will be updated when the entity mapping determines that there is a local entity corresponding to an incoming remote entity. When set to `false` no existing entities will be updated and that will result in no action to be taken for incoming entities that do have a corresponding local entity.

## Features

Currently, defining the `import_entity` operation for a synchronization will not do anything by itself. An import can be triggered with some custom code.

```
# Import the remote user that corresponds to the local user with ID `12`.
$user = \Drupal::service('entity_type.manager')->getStorage('user')->load(12);
$import_manager = \Drupal::service('entity_sync.import.manager');
$import_manager->importLocalEntity('user', $user);
```

The Entity Synchronization module provides a base form at (`entity_sync/src/Form/ImportBase.php`) that can be extended to provide a button that triggers an import of the corresponding remote entity. It can be used in combination with a block that is placed on the entity's view page. It is planned to have the Entity Synchronization module automatically provide such forms/blocks based on configuration, but currently custom code is required.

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