### Abort Transition
```csharp
public override Task OnTransitedFrom(TransitionContext transitionContext)
{
    transitionContext.AbortTransition = true;

    return base.OnTransitedFrom(transitionContext);
}
```