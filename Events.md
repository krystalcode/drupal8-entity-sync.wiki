The Entity Synchronization module dispatches events at different stages of an operation being executed. Here is a summary of those events and their possible uses.

The event names can be seen at `entity_sync/src/Import/Event/Events.php` and `entity_sync/src/Export/Event/Events.php`.

### Pre-initiate event

The pre-initiate event can be used to perform any action that is not considered part of the operation but it needs to be performed before the operation is actually executed. For example, when importing profile data for a user we may want to make sure that the user itself is imported first. An event subscriber can be written that triggers an import of the corresponding user on a profile data import pre-initiate event.

Pre-initiate events have the ability to cancel the operation when there is a failure or an expectation not fulfilled. In the example above, if the user import fails then the profile data import can be cancelled. See `entity_sync/src/Event/PreInitiateOperationEvent.php` for details.

Another example is the locking mechanism that the Entity Synchronization module provides for managed list imports. The operation is locked as the last pre-initiate event reaction just before the actual operation has initiated.

### Initiate event

The initiate event can be used to perform any action that should be considered part of the actual operation, but should be performed before it.

### Terminate event

The terminate event can be used to perform any action that should be considered part of the actual operation, but should be performed after it.

An example is the default entity mapping mechanism that uses the remote ID and changed fields. When a local entity is exported, those fields are updated in a terminate operation event. It's still part of the operation but it is run after it when we have the response from the remote resource.

### Post-terminate event

The post-terminate event can be used to perform any action that is not considered part of the actual operation, but should be performed after the operation has terminated.

An example is the locking mechanism that the Entity Synchronization module provides for managed list imports. The operation is unlocked as the first post-initiate event reaction just after the actual operation has terminated.