`Constraint` option determines whether the rule should be invoked or not.

<table><tr><td>Must be set in the <code>Initialize</code>, or the <code>InitializeAsync</code> method.</td></tr></table>

###### Example ######
```csharp
class QualifiesForFreeShipping : Rule<Order>
{   
    // If the order amount is greater than $50, then the Invoke method is called.
    public override void Initialize() => 
        Configuration.Constraint = order => order.Total > 50m;
    
    public override IRuleResult Invoke() => Model.FreeShipping = true;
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