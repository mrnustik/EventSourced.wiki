To make writing tests easier we have added a package `EventSourced.TestsSupport` that contains static helpers to help you create aggregate root instance from the list of serialized events or its serialized state. This can be especially useful in combination with the _EventSourced_ [[Diagnostics|Diagnostics]].

Example usage:
```
[Fact]
public void RemoveItemFromContainer_WhenExists_RemovesIt()
{
    //Arrange
    Guid warehouseItemId = new Guid("23707e9a-924e-4b6e-a787-837a488b1664");
    var containerAggregateRoot = TestAggregateRootFactory.CreateAggregateFromEvents<ContainerAggregateRoot>(new Guid( "bc6d3c2f-5b26-4a3f-8bbe-7812ad6181e9"), "JSON array of existing events");
    
    //Act
    containerAggregateRoot.RemoveItemFromContainer(warehouseItemId, 50);
    
    //Assert
    containerAggregateRoot.WarehouseItemsInContainer.Should()
                            .ContainSingle(x => x.WarehouseItemId == warehouseItemId)
                            .Which.Amount.Should()
                            .Be(50);
}
```