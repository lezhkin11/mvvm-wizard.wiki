### Inherit from _StepViewModelBase_

#### Moving from Step (*OnTransitedFrom*)
```csharp
public class RegistrationViewModel : StepViewModelBase
{
    public override Task OnTransitedFrom(TransitionContext transitionContext)
    {
        if (transitionContext.TransitToStep < transitionContext.TransitedFromStep)
        {
            // Moving back
            return;
        }

        if (transitionContext.IsSkipAction)
        {
            // Skip button clicked
            return;
        }

        // Save data here
        await Task.Delay(3000);
    }
}
```

#### Moving to Step (*OnTransitedTo*)
```csharp
public class RegistrationSummaryViewModel : StepViewModelBase
{
   public override Task OnTransitedTo(TransitionContext transitionContext)
   {
      // Load data here
      return base.OnTransitedTo(transitionContext);
   }
}
```