Marks the rule to be skipped.

<table><tr><td>Must be set in <code>Initialize</code>, or <code>InitializeAsync</code> method.</td></tr></table>

###### Example ######
```csharp
class IsValidAmount : Rule<Order>
{
    public override IRuleResult Invoke()
    {
        if (Model.Amount <= 0.0m) throw new InvalidOperationException();            
        
        return null;
    }

    // Skip this rule
    public override void Initialize() => Configuration.Skip = true;        
}
```