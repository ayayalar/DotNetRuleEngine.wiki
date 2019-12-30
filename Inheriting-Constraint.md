Nested rules can inherit the constraint from the rule containing them (see example below). However, if the constraint is not relevant to a nested rule, you can override it.

<table><tr><td>Must be set in the <code>Initialize</code>, or the <code>InitializeAsync</code> method.</td></tr></table>

###### Example

```csharp
class UpdateShipping : Rule<Order>
{
    public override void Initialize()
    {
        // Set constraint
        Configuration.Constraint = c => c.Price > 50m;
        
        // All nested rules will inherit the constraint defined in this rule.
        Configuration.NestedRulesInheritConstraint = true;
        
        // UpdatePromoCode inherits the constraint 
        AddRules(new UpdatePromoCode());
    }
    
    public override IRuleResult Invoke()
    {
        Model.FreeShipping = true;
        return null;
    }
}
```

```csharp
// UpdatePromoCode inherits the constraint from UpdateShipping
class UpdatePromoCode : Rule<Order>
{
    public override void Initialize() =>  AddRules(new EmailConfirmation());

    public override IRuleResult Invoke()
    {
        Model.PromoCode = "156485";
        return null;
    }
}
```

```csharp
// Overrides inherited constraint from UpdateShipping
class EmailConfirmation: Rule<Order>
{
    public override void Initialize()
    {
        Configuration.Constraint = c => true;
    }
    public override IRuleResult Invoke() => null;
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