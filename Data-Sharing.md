Rules can share data with the other rules.

###### Example ######
```csharp
class UpdateDescription : Rule<Product>
{
    public override IRuleResult Invoke()
    {
        // Store data to share with the other rules
        TryAdd("Description", "Desktop Computer");

        return null;
    }
}
```
```csharp
class UpdateName : Rule<Product>
{
    public override IRuleResult Invoke()
    {
        // Retrieve data from another rule
        var description = TryGetValue("Description").To<string>();

        return null;
    }
}
```

> TryGetValue blocks until the value is fetched. Throws ```TimeoutException``` after 15 seconds. (Timeout value can be overwritten).

> Since synchronous rules invoked serially, you can only share data from the rules that's already been invoked.

###### Async Example ######
```csharp
class UpdateDescription : RuleAsync<Product>
{
    public override async Task<IRuleResult> InvokeAsync()
    {
        await TryAddAsync("Description", Task.FromResult<object>(Model.Total));
	return await RuleResult.Nil()
    }
}
```
```csharp
class UpdateName : RuleAsync<Product>
{
    public override async Task<IRuleResult> InvokeAsync()
    {
	var description = (string) await TryGetValueAsync("Description");
	return await RuleResult.Nil()
    }
}
```