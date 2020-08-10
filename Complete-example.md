This is a synchronization configuration that will synchronize users between a Drupal site and a remote resource.

```
# entity_sync.sync.user.yml
id: user
local_entity:
  type_id: user
  remote_id_field: sync_remote_id
  remote_changed_field: sync_remote_changed
remote_resource:
  provider_id: external_erp
  name: User
  id_field: userId
  changed_field:
    name: lastUpdated
    format: string
  client:
    type: service
    service: my_module.entity_sync_client.user
operations:
  import_list:
    status: true
    create_entities: true
    update_entities: true
    state:
      manager: entity_sync
      lock: true
  import_entity:
    status: true
    create_entities: false
    update_entities: true
  export_entity:
    status: true
    create_entities: true
    update_entities: true
    queue: true
    state:
      manager: entity_sync
field_mapping:
  -
    machine_name: field_first_name
    remote_name: firstName
  -
    machine_name: field_last_name
    remote_name: lastName
    export:
      status: false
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