Terminates the execution of the remaining rules.

<table><tr><td>Caution with Async/Parallel rule(s). It may not work  as expected due to the nature of parallelism. Consider using <code>ParallelConfiguration</code> option with Parallel rules.</td></tr></table>

###### Example ######
```csharp
class IsValidAmount : Rule<Order>
{   
    public override IRuleResult Invoke()
    {
        if (Model.Amount <= 0.0m) Configuration.Terminate = true;
        
        return null;
    }     
}
```