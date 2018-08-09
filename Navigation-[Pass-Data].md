### Shared Context
#### Send Data
```csharp
public class RegistrationViewModel : StepViewModelBase
{
    ...

    /// <inheritdoc />
    public override async Task OnTransitedFrom(TransitionContext transitionContext)
    {
        if (transitionContext.TransitToStep < transitionContext.TransitedFromStep)
        { 
            // Moving back
            return;
        }

        transitionContext.SharedContext["UserDetails"] = new UserDetails(this.FirstName, this.LastName, this.Email);

        await Task.Delay(3000);
    }

    ...
}
```

#### Receive Data
```csharp
public class RegistrationSummaryViewModel: StepViewModelBase
{
    ...

    /// <inheritdoc />
    public override Task OnTransitedTo(TransitionContext transitionContext)
    {
        this.UserDetails = transitionContext.SharedContext["UserDetails"] as UserDetails;
        
        return base.OnTransitedTo(transitionContext);
    }

    ...
}
```