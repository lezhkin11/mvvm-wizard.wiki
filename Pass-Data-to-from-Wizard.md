```xml
<controls:Wizard SharedContext="{Binding SharedContext}">
...
</controls:Wizard>
```

```csharp
    public partial class SimpleDemoDialog
    {
        public SimpleDemoDialog()
        {
            this.SharedContext = new Dictionary<string, object>();
            this.SharedContext["In"] = 88;

            this.InitializeComponent();
        }

        public Dictionary<string, object> SharedContext { get; }
    }
```