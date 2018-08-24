```Initialize``` or ```InitializeAsync``` methods meant to be used for rule engine related initializations. Such as, setting up the configuration options ```Constraint```, ```ExecutionOrder```, etc.


###### Example


```csharp
class UpdateTotal : RuleAsync<Order>
{
    public override Task InitializeAsync()
    {
        Configuration.Constraint = m => m.FreeShipping;

        IsParallel = true;		
        return Task.FromResult<object>(null);
    }

    public async override Task<IRuleResult> InvokeAsync()
    {
        return await RuleResult.Nil();
    }
}
```

###### Model

```csharp
class Order
{
    public int Id { get; set; }
    public decimal Total { get; set; }
    public bool FreeShipping { get; set; }
}
```