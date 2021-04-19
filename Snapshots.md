To reduce performance hit when rebuilding an aggregate from events you can define snapshotting strategy. Snapshotting strategy defines how often a snapshot of the aggregate is created. When snapshots exist they are used for rebuilding the aggregate state from events that happened only after the snapshot was created.

By default, EventSourced provides a strategy that is used for every N enqueued events in the aggregate. This method can be defined in the options section of the `AddEventSourced` call in the `ServiceCollection`.

The following example shows the configuration of snapshotting strategy that creates a snapshot for every five events appended to the aggregate.
```
services.AddEventSourced(options => options.AddEntityFrameworkSupport(o => o.UseSqlServer(Configuration.GetConnectionString("EventStore")))
                                           .UseEntityFrameworkEventStore()
                                           .UseInMemoryProjectionStore()
                                           .UseEntityFrameworkSnapshotStore()
                                           .UseEventCountBasedSnapshotStrategy(5)
```

You can also define your custom snapshotting strategy by implementing the `ISnapshotCreationStrategy` interface and adding it to `ServiceCollection`.