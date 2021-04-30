

## Registration

In order to react to external events within your application, you need to register event handlers in the configuration section of the `AddEventSourced` service collection extension method. 

These event handlers will be called every time an external event is triggered within the application through the `IExternalEventPublisher` interface. If you need a custom external event triggering mechanism just use this interface to publish your events within the application.

## Web API events

To add external event support through a Web API install NuGet Package `EventSourced.ExternalEvents.API` and register it within your application startup. This package will listen for POST requests on the specified endpoint and trigger them within the application. In order for this triggering to work, you have to use the exact format that is shown below.

Registration: 
```
public void ConfigureServices(IServiceCollection services) 
{
    ...
    services.AddEventSourcedExternalEventsWebApi(new EventSourcedExternalWebApiOptions("/EventSourced/ExternalEvents"));
    ...
}

public void Configure(IApplicationBuilder app, IWebHostEnvironment env) 
{
    ...
    app.UseEventSourcedExternalEventsWebApi();
    ...
}
```

Example payload of the external event:
```
{
   "EventName" : "NewItemsImportedExternalEvent",
   "EventData": 
   {       
        "WarehouseItemId" : "4af48b93-7c96-49d0-b055-f19380636563",
        "Amount": "2"
   }
}
```