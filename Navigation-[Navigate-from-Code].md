### Navigating from View-Model
```csharp
public class RegistrationViewModel : StepViewModelBase
{
    ...

    public void NavigationFromCode()
    {
        this.TransitionController.NextStepCommand.Execute();
        this.TransitionController.PreviousStepCommand.Execute();
        this.TransitionController.SkipStepCommand.Execute();
        this.TransitionController.FinishCommand.Execute(); 
        // this.TransitionController.FinishCommand.Execute(YOUR_OBJECT); 
   }

   ...
}
```
