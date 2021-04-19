In order to read information from the event store, you can use projections.

Event sourced defines two types of projections:
* Automatic projections - these are being rebuilt every time an event is appended to aggregate,
* Manual projections - these are rebuilt on demand when you need them.

These two types are also differentiated into: 
* Generic projections - these can be linked to any of the events that are being emitted in the system
* Aggregate projections - these are linked to one specific aggregate and are created with each of the created aggregate instances

# Automatic projections

Automatic projections need to be registered in the options section of registering the EventSourced library to your `ServiceCollection`. As mentioned before these projections are rebuilt every time the event they are reacting to is emmitted into the system. Automatic projections are also persisted every time they are changed.

Sample registration of projection:
```
options.RegisterAutomaticProjection<ImportLocationProjection>()
       .RegisterAutomaticProjection<AllWarehouseItemsListProjection>()
       .RegisterAutomaticAggregateProjection<WarehouseItemDetailProjection, WarehouseItemAggregateRoot>();
```

When you need to load a specific projection just inject `IProjectionStore` interface into your class. This interface provides generic methods for loading a concrete type of projection.

Example of loading a projection store:
```
class GetAllContainersApplicationService : ApplicationServiceBase, IGetAllContainersApplicationService
{
    private readonly IProjectionStore _projectionStore;

    public GetAllContainersApplicationService(IProjectionStore projectionStore)
    {
        _projectionStore = projectionStore;
    }

    public async Task<ICollection<ContainerListItemModel>> GetAllAsync(CancellationToken ct)
    {
        var projection = await _projectionStore.LoadProjectionAsync<AllContainersProjection>(ct);
        if (projection == null)
        {
            return new List<ContainerListItemModel>();
        }
        return projection.Containers.Select(c => new ContainerListItemModel(c.ContainerId, c.Identifier))
                            .ToList();
    }
}
```

# Manual projections

Manual projections are rebuilt only when requested. This type of projections can be used for any statistical information that is not accessed a lot and can be rebuilt only when a user does an operation he performs only occasionaly.

The projections can be rebuilt using a `IManualProjectionBuilder` interface as seen in the following example:
```
internal class GetAllWarehouseItemsApplicationService : ApplicationServiceBase, IGetAllWarehouseItemsApplicationService
{
    private readonly IManualProjectionBuilder _manualProjectionBuilder;

    public GetAllWarehouseItemsApplicationService(IManualProjectionBuilder manualProjectionBuilder,
                                                    IProjectionStore projectionStore)
    {
        _manualProjectionBuilder = manualProjectionBuilder;
        _projectionStore = projectionStore;
    }

    public async Task<ICollection<WarehouseLisItemModel>> GetAllAsync(CancellationToken ct)
    {
        var allWarehouseItemsListProjection =
            await _manualProjectionBuilder.BuildProjectionAsync<AllWarehouseItemsListProjection>(ct);
        var warehouseItems = allWarehouseItemsListProjection.Items;
        return warehouseItems.Select(i => new WarehouseLisItemModel(i.Id, i.Title))
                                .ToList();
    }
}
```