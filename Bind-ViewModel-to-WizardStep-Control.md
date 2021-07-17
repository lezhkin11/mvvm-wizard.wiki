# Enable/Disable Transition Buttons

Bind `IsEnabled` of the Next Button to your viewmodel's property.

`UnderlyingDataContext` - holds a ViewModel of the `RegistrationView`

So, create property `MyIsEnabled` in your ViewModel (`RegistrationViewModel`) and bind it like this

```
<controls:WizardStep 
         x:Name="RegistrationStep" 
         ViewType="{x:Type simple:RegistrationView}"  
         ForwardButtonIsEnabled="{Binding UnderlyingDataContext.MyIsEnabled, RelativeSource={RelativeSource Self}}"/>
```

See commit https://github.com/lezhkin11/mvvm-wizard/commit/6667b4cff85377bd4c417370b71e912ef2afb4c3