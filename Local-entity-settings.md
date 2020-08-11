## Settings available
The following options are available for the `local_entity` section of a synchronization configuration.

### `type_id`
Required

The type ID of the entities that will be synchronized.

### `bundle`
Optional, required if the entity type has bundles

The bundle of the entities that will be synchronized. If the entity type does not have bundles it should be ommitted; setting it will have no effect. If the entity type does have bundles it is required; a synchronization can only operate on a specific bundle for the given entity type.

When importing, Entity Synchronization needs to know which bundle the mapped local entity is of whether the import is an update or a create.
* When creating a new entity, it is required to set the bundle of the entity being created.
* When updating an existing entity, the default entity mapping determines the entity by the remote ID field. There could exist another entity of the same type but of different bundle that was also imported as part of another synchronization having the same remote ID pointing to a different remote resource. To prevent this from happening it is required to define the bundle.

### `remote_id_field`
Optional, required when using the default entity mapping

The default entity mapping mechanism provided by the Entity Synchronization module stores the ID of the remote entity in a field on the local entity. This commonly happens during an import when the remote entity is imported for the first time, or during an export when the entity is first created locally and then exported to the remote resource.

Thereafter, the value of the remote ID field is used to determine which local entity will be updated when the remote entity has changes, or which remote entity to export the changes to when the local entity has been updated.

The default entity mapping mechanism can be replaced by a custom one using event subscribers.

The remote ID field is expected to be a simple field (where the value does not have multiple properties) and it is commonly of `integer` or `string` field type.

### `remote_changed_field`
Optional, required when importing a list of recently created or updated entities

The Entity Synchronization module supports regular imports of lists of recently created or updated entities. When a remote entity is updated it is expected to show up on the list. When the changes are imported to the corresponding local entity the time that the entity was last updated on the remote resource is stored in this field.

It is then used in a couple of different ways:
* Prevent exporting changes that are a result of an import of the same synchronization.
* Prevent importing changes that have already been imported from the same synchronization (pending).

The remote changed field is expected to be of `timestamp` type.

## Examples
### Entity without bundles

This example is part of a synchronization that imports/exports users.

```
# entity_sync.sync.user.yml
local_entity:
  type_id: user
  remote_id_field: sync_remote_id
  remote_changed_field: sync_remote_changed
```


### Entity with bundles

This example is part of a synchronization that imports/exports content items of type `article`.

```
# entity_sync.sync.node__article.yml
local_entity:
  type_id: node
  bundle: article
  remote_id_field: sync_remote_id
  remote_changed_field: sync_remote_changed
```