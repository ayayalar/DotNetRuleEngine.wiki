Rules can have ```ExecutionOrder``` to be invoked in a specific order.
<table>
<tr><td>
Must be set in <code>Initialize</code>, or <code>InitializeAsync</code> method.
</td></tr>
</table>

<table>
<tr><td>
Parallel rules cannot have both <code>Parallel</code> and <code>ExecutionOrder</code> specified. Otherwise the parallel option would be ignored.
</td></tr>
</table>

In the proceeding example, the order of execution would be ```ValidateProductAmount```, and then the ```ValidateProductName``` based on the ```ExecutionOrder``` specified in the rules.

###### Example ######
```csharp
class ValidateProductAmountAsync : RuleAsync<Order>
{
    public override async Task InitializeAsync()
    {
	if (Model.Id == 1) Configuration.ExecutionOrder = 2;
	await Task.FromResult<IRuleResult>(null);
    }
    public override async Task<IRuleResult> InvokeAsync()
    {
        return await Task.FromResult<IRuleResult>(null);
    }
}
```

```csharp
class ValidateProductNameAsync : RuleAsync<Order>
{
    public override async Task InitializeAsync()
    {
	if (Model.Id == 1) Configuration.ExecutionOrder = 1;
	await Task.FromResult<IRuleResult>(null);
    }

    public override async Task<IRuleResult> InvokeAsync()
    {
	return await Task.FromResult<IRuleResult>(null);
    }
}   
```