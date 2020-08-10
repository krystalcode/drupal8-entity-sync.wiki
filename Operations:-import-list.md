## Settings available

The operation for importing a list of entities is defined under the `operations` section of the synchronization configuration with the `import_list` key.

### `status`
Required, boolean

When set to `false` no list imports will be executed.

### `create_entities`
Optional, boolean

Indicates whether new entities will be created when the entity mapping determines that there is no local entity corresponding to an incoming remote entity. When set to `false` no new entities will be created and that will result in no action to be taken for incoming entities that do not have a corresponding local entity.

### `update_entities`
Optional, boolean

Currently not implemented; will be used to indicate whether existing entities will be updated when the entity mapping determines that there is a local entity corresponding to an incoming remote entity. When set to `false` no existing entities will be updated and that will result in no action to be taken for incoming entities that do have a corresponding local entity.

### `state`
Optional, mapping

The Entity Synchronization module supports the concept of state management. That is, a provider (most commonly the Entity Synchronization module itself) is managing operations. For importing lists, state management constitutes of the following.
* Run sequential imports of lists of recently created or updated entities; an import continues where the last import stopped based on the remote changed field.
* Lock import list operations, that is prevent an import from starting while another one is already in progress as that can cause problems in many cases.

Sub-properties that should be set:
* `manager`: the name of the state management provider.
* `lock`: set to `true` to prevent running concurrent imports.

The following sub-properties should currently be passed via context for imports of lists of recently created or updated entities:
* `fallback_start_time`: when a managed import runs, it continues where the last import stopped. If that information is not available (e.g. on the first import) this setting defines the starting time (in Unix-timestamp format) that will be requested from the remote resource.
* `max_interval`: the maximum interval in seconds that of the time period that defines the entities that will be requested from the remote resource i.e. entities created or updated within that time period.

## Features

Currently, no list imports is not automatically scheduled by the Entity Synchronization module. It is required to schedule the imports in a custom module via `hook_cron`, or ideally by a Ultimate Cron job configuration file.

The following function can be called either in `hook_cron` or as the callback in a Ultimate Cron job to run the list imports. For options that can be passed on to the import entity manager, see `entity_sync\src\Import\ManagerInterface.php`.

```
/**
 * Runs the `import_list` operation for the `user` synchronization.
 */
function my_module_entity_sync___user() {
  \Drupal::service('entity_sync.import.manager')->importRemoteList('user');
}
```

## Examples

This is part of a synchronization that imports a list of recently created or updated users from a remote resource.

```
# entity_sync.sync.user.yml
operations:
  import_list:
    status: true
    create_entities: true
    update_entities: true # false would currently have no effect.
    state:
      manager: entity_sync
      lock: true
```