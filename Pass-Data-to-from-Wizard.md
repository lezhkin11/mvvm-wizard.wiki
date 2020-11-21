```xml
<controls:Wizard SharedContext="{Binding SharedContext}">
...
</controls:Wizard>
```

```csharp
    public partial class ViewModel
    {
        public ViewModel()
        {
            this.SharedContext = new Dictionary<string, object>();
            this.SharedContext["In"] = 88;
        }

        public Dictionary<string, object> SharedContext { get; }
    }
```

### Finish command returns [Shared Context] as well

```xml
<controls:Wizard FinishCommand="{Binding CloseCommand}">
...
</controls:Wizard>
```

```csharp
    public partial class ViewModel
    {
        public ViewModel()
        {
            this.CloseCommand = new SimpleGenericCommand<Dictionary<string, object>>(CloseWizard);
        }

        private void CloseWizard(Dictionary<string, object> sharedContext)
        {
            this.Close();
        }

        public ICommand CloseCommand { get; }
```
