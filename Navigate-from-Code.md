### Navigating from View-Model
```csharp
public class RegistrationViewModel : StepViewModelBase
{
    ...

    public void NavigationFromCode()
    {
        this.TransitionController.NextStepCommand.Execute(null);
        this.TransitionController.PreviousStepCommand.Execute(null);
        this.TransitionController.SkipStepCommand.Execute(null);
        this.TransitionController.FinishCommand.Execute(null);
   }

   ...
}
```
