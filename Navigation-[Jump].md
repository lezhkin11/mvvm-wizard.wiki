### Jump to Step
```csharp
public override Task OnTransitedFrom(TransitionContext transitionContext)
{
    // initial index was 1, changing it to 2 will force wizard navigating to third step (instead of second)
    transitionContext.TransitToStep = 2;

    return base.OnTransitedFrom(transitionContext);
}
```

### Get Index of the Step
```xml
<controls:Wizard>
    <controls:WizardStep x:Name="WelcomeStep"  ViewType="{x:Type simple:WelcomeView}"  />
    <controls:WizardStep x:Name="RegistrationStep" ViewType="{x:Type simple:RegistrationView}" />
    <controls:WizardStep x:Name="SummaryStep"  ViewType="{x:Type simple:RegistrationSummaryView}" />
</controls:Wizard>
```

```csharp
public override Task OnTransitedFrom(TransitionContext transitionContext)
{
    int index = transitionContext.StepIndices.First(x => x.Value == "SummaryStep").Key;
    transitionContext.TransitToStep = index;

    return base.OnTransitedFrom(transitionContext);
}
```