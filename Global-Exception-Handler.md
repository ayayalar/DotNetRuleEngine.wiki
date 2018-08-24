Reacts to unhandled exceptions of other rules. Set the ```IsGlobalExceptionHandler``` option to `true` to mark the rule as `GlobalExceptionHandler`.

<table><tr><td>Must be set in <code>Initialize</code> method.</td></tr></table>
<table><tr><td>Only one <code>GlobalExceptionHandler</code> can be defined in a given RuleEngine instance.</td></tr></table>
<table><tr><td><code>GlobalExceptionHandler</code> wont't be invoked if there is an <a href="https://github.com/ayayalar/DotNetRuleEngine/wiki/ExceptionHandler-Rules">ExceptionHandler</a> rule set to observe the rule throwing exception.</td></tr></table>

###### Example ######
In the following example ```HandleException``` is a `GlobalExceptionHandler`. It'd be invoked when ```UpdateShipping``` rule throws exception.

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
class HandleException : Rule<Order>
{
    public override void Initialize()
    {
        // Flag rule to be a global exception handler
        IsGlobalExceptionHandler = true;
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
    .ApplyRules(new UpdateShipping(), new HandleException())
    .Execute()
```