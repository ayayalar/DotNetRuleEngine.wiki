The ExceptionHandler rule can react to unhandled exceptions of another rule. Set the ```IsExceptionHandler``` flag to true, specify a rule to listen using ```ObserveRule``` property. Can be very useful in rollback scenarios.

<table><tr><td>Must be set in <code>Initialize</code> method.</td></tr></table>

###### Example ######
In the following example ```HandleUpdateShippingException``` is an ExceptionHandler Rule. It gets invoked only if ```UpdateShipping``` rule throws exception.

```csharp
class UpdateShipping : Rule<Order>
{
    public override IRuleResult Invoke()
    {
        throw new Exception();
    }
}
```

```csharp
class HandleUpdateShippingException : Rule<Order>
{
    public override void Initialize()
    {
        // Flag rule to be an exception handler
        IsExceptionHandler = true;

        // Specify rule to monitor for exceptions.
        ObserveRule = typeof(UpdateShipping);
    }

    public override IRuleResult Invoke()
    {
        // Exception from the UpdateShipping rule gets assigned to the UnhandledException property.
        if (UnhandledException.GetType() == typeof(Exception)
        {
            // Handle exception.
        }
        return null;
    }
}
```

#### Invoke Rule(s)

```csharp    
var ruleResults = await RuleEngine<Order>.GetInstance(order)
    .ApplyRules(new UpdateShipping(), new HandleUpdateShippingException())
    .Execute()
```