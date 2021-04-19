# Events

Since in event sourcing the whole system state is being stored as a series of events you need to define events, that are generated in your system. Events in Event Sourced library are defined by simply creating a subclass of `DomainEvent` class.

Example of domain event in EventSourced library: 
```
using EventSourced.Domain.Events;

public class MoneyWithdrawnEvent : DomainEvent 
{
    public int Amount { get; }
   
    public MoneyWithdrawnEvent(int amount) 
    {
        Amount = amount;
    }
}
```

The domain event class to meet only one requirement: 
* It has to be serializable to a JSON object (which EventSourced uses for the persistence of the domain event)

# Aggregates

Aggregates in the EventSourced library are defined by their aggregate root. Aggregate roots are defined by subclassing the `AggregateRoot` class. This class provides needed methods for enqueuing of created domain events (via the `EnqueueAndApplyEvent` method). 

Aggregates are identified via a `Guid based identifier. In order for EventSourced to work, you have to define a constructor that has a single parameter of type `Guid` and passes it to the base class constructor, this constructor can be made private to make it inaccessible from other places in code.

The aggregate also has to define `Apply` method for each event it creates. **You should only make changes to the aggregates state via this and not in the aggregates methods.** These methods can be made private so you don't mess up your aggregate roots signature.

```

public class BankingAccountAggregateRoot : AggregateRoot
{
    public BankingAccountAggregateRoot(int initialAmount, string bankAccountNumber)
        : base(Guid.NewGuid())
    {
        EnqueueAndApplyEvent(new BankingAccountCreatedEvent(initialAmmount, bankAccountNumber));
    }

    public int Amount { get; private set; }
    public string BankAccountNumber { get; private set; }

    public void WithdrawMoney(int amount) 
    {
        if(Amount < amount)
        {
            throw new InsufficientFundsException();
        }
        EnqueueAndApplyEvent(new MoneyWithdrawnEvent(amount));
    }

    private void Apply(BankingAccountCreatedEvent domainEvent)
    {
        Amount = domainEvent.InitialAmount;
        BankAccountNumber = domainEvent.BankAccountNumber;
    }

    private void Apply(MoneyWithdrawnEvent domainEvent) 
    {
        Amount -= domainEvent.Amount;
    }
}
```

# Value Objects

We also provide a base class for your value objects. If you inherit from a ValueObject base class your value object will automatically provide necessary methods for equality components simply by properties you define on it.

# Repositories

In order to persist events that have been enqueued in your aggregates and access existing aggregates, we define a generic `IRepository<>` implementation that provides required methods for storing and reading existing aggregates from the application. The repository uses asynchronous methods for storage and allows passing of `CancellationToken` for cancelling of all of the operations.

You can access it by injecting it from your dependency injection container.

```
public WithdrawMoneyFromAccountApplicationService  
{
    private IRepository<BankingAccountAggregateRoot> _bankingAccountRepository; 

    public WithdrawMoneyFromAccountApplicationService(IRepository<BankingAccountAggregateRoot> bankingAccountRepository)
    {
        _bankingAccountRepository = bankingAccountRepository;
    }

    public async Task WithdrawMoneyFromAccount(Guid accountId, int amount, CancellationToken ct) 
    {
        var account = await _bankingAccountRepository.GetByIdAsync(accountId, ct);
        account.WithdrawMoney(amount);
        await _bankingAccountRepository.SaveAsync(account, ct);
    }
}
```
