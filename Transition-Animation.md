### Disable Animation
Use *IsTransitionAnimationEnabled* property
```xml
<controls:Wizard IsTransitionAnimationEnabled="False">
    <controls:WizardStep ViewType="{x:Type simple:WelcomeView}" BackButtonVisibility="Collapsed" />
    <controls:WizardStep ViewType="{x:Type simple:RegistrationView}" />
    <controls:WizardStep ViewType="{x:Type simple:RegistrationSummaryView}" ForwardButtonTitle="Finish" />
</controls:Wizard>
```

### Custom Animation
```csharp
var customAnimation = new Storyboard();
AnimationTimeline animationForward =
    new DoubleAnimation
        {
            Duration = new Duration(TimeSpan.FromMilliseconds(2000)),
            From = 0.2,
            To = 1.0,
            DecelerationRatio = 0.9
        };
    
Storyboard.SetTargetProperty(animationForward, new PropertyPath(nameof(UIElement.Opacity)));
customAnimation.Children.Add(animationForward);

this.Wizard.ForwardTransitionAnimation = customAnimation;
```