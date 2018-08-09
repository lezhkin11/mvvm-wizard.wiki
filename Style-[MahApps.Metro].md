### Include `WizardMahAppsMetroStyle` dictionary
```xml
<ResourceDictionary Source="pack://application:,,,/MvvmWizard;component/Styles/WizardMahAppsMetroStyle.xaml" />
```

### App.xaml Example
```xml
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
                
            <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Controls.xaml" />
            <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Fonts.xaml" />
            <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Colors.xaml" />
                
            <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Accents/Orange.xaml" />
            <ResourceDictionary Source="pack://application:,,,/MahApps.Metro;component/Styles/Accents/BaseDark.xaml" />

            <!-- Must go after MahApps Resources -->
            <ResourceDictionary Source="pack://application:,,,/MvvmWizard;component/Styles/WizardMahAppsMetroStyle.xaml" />

        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</Application.Resources>
```