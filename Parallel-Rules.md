Parallel rules derive from async rules, except they run in parallel. The order of execution is not guaranteed.

<table><tr><td>Parallel rules ignore the <code>ExecutionOrder</code> flag.</td></tr></table>
<table><tr><td>Must be set in the <code>Initialize</code> method.</td></tr></table>

###### Example ######

```csharp
class QualifiesForFreeShipping: RuleAsync<Order>
{ 
    public override Task InitializeAsync()
    {
         IsParallel = true;
         return Task.FromResult<object>(null);
    }

    public async override Task<IRuleResult> InvokeAsync()
    {
        // Order instance accessible through the Model property.
        if (Model.Amount > 50.0m) Model.FreeShipping = true;
        
        return await Task.CompletedTask;
    }
}
```

#### Invoke Asynchronous/Parallel Rule(s)

```csharp    
var ruleResults = await RuleEngine<Order>.GetInstance(order)
    .ApplyRules(new QualifiesForFreeShipping())
    .ExecuteAsync()
```

> Returning result from a rule is optional. Use it if additional output (e.g. error message, code, etc.) needed. In most cases the ```Model``` should be the input and the output of the rule engine.