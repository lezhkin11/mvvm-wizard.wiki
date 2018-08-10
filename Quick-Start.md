### Installation
Install [MvvmWizard Package](https://www.nuget.org/packages/MvvmWizard)

```
Install-Package MvvmWizard
```

### Preparing Library for Usage
Adjust a `ViewResolver` (Usually, it's IoC container).

```csharp
using MvvmWizard.Classes;

WizardSettings.Instance.ViewResolver = viewType => unityContainer.Resolve(viewType);
```
### Create Wizard Control
`xmlns:controls="clr-namespace:MvvmWizard.Controls;assembly=MvvmWizard"`

```xml
<controls:Wizard FinishCommand="{Binding CloseCommand}">
    <controls:WizardStep ViewType="{x:Type simple:WelcomeView}" BackButtonVisibility="Collapsed" />
    <controls:WizardStep ViewType="{x:Type simple:RegistrationView}" />
    <controls:WizardStep ViewType="{x:Type simple:RegistrationSummaryView}" ForwardButtonTitle="Finish" />
</controls:Wizard>
```
Each view will be created on **first** navigation.

### Direct Content for WizardStep
Alternatively, you could set content directly to the step. <br /> 
If you don't use `ViewType`,
then you don't need to configure `WizardSettings.Instance.ViewResolver` (usual WPF behaviour).

```xml
<controls:Wizard FinishCommand="{Binding CloseCommand}">

    <!--<controls:WizardStep ViewType="{x:Type simple:WelcomeView}" BackButtonVisibility="Collapsed" />-->

     <controls:WizardStep BackButtonVisibility="Collapsed">
         <simple:WelcomeView />
     </controls:WizardStep>

    <controls:WizardStep ViewType="{x:Type simple:RegistrationView}" />
    <controls:WizardStep ViewType="{x:Type simple:RegistrationSummaryView}" ForwardButtonTitle="Finish" />
</controls:Wizard>
``` 