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