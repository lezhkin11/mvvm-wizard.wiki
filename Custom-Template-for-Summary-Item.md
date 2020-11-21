### Create resource dictionary with your custom style/template (_RectangleWizardStepStyle.xaml_)

Take latest original template from **_MvvmWizard -> Themes -> WizardStep_** and apply required changes (below we changed from Ellipse to Rectangle)

```xml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                    xmlns:controls="clr-namespace:MvvmWizard.Controls;assembly=MvvmWizard">

    <ControlTemplate x:Key="CustomWizardStepTemplate" TargetType="controls:WizardStep">
        <Rectangle x:Name="SummaryItem" 
                 Width="{TemplateBinding SummaryItemWidth}"
                 Height="{TemplateBinding SummaryItemHeight}" 
                 Fill="{TemplateBinding SummaryItemBrush}" 
                 Margin="{TemplateBinding Margin}" 
                 ToolTip="{TemplateBinding ToolTip}"/>

        <ControlTemplate.Triggers>
            <!-- Active Item -->
            <Trigger Property="IsSelected" Value="True">
                <Setter TargetName="SummaryItem" Property="Width" Value="{Binding ActiveSummaryItemWidth, RelativeSource={RelativeSource TemplatedParent}}" />
                <Setter TargetName="SummaryItem" Property="Height" Value="{Binding ActiveSummaryItemHeight, RelativeSource={RelativeSource TemplatedParent}}" />
                <Setter TargetName="SummaryItem" Property="Fill" Value="{Binding ActiveSummaryItemBrush, RelativeSource={RelativeSource TemplatedParent}}" />
            </Trigger>

            <!-- Processed Item -->
            <MultiTrigger>
                <MultiTrigger.Conditions>
                    <Condition Property="IsSelected" Value="False" />
                    <Condition Property="IsProcessed" Value="True" />
                </MultiTrigger.Conditions>
                <Setter TargetName="SummaryItem" Property="Fill" Value="{Binding ProcessedSummaryItemBrush, RelativeSource={RelativeSource TemplatedParent}}" />
            </MultiTrigger>

            <MultiTrigger>
                <MultiTrigger.Conditions>
                    <Condition Property="IsSelected" Value="False" />
                    <Condition Property="IsMouseOver" Value="True" />
                </MultiTrigger.Conditions>
                <Setter TargetName="SummaryItem" Property="Fill" Value="{Binding SummaryItemMouseOverBrush, RelativeSource={RelativeSource TemplatedParent}}" />
            </MultiTrigger>
        </ControlTemplate.Triggers>
    </ControlTemplate>

    <Style TargetType="controls:WizardStep" BasedOn="{StaticResource {x:Type controls:WizardStep}}">
        <Setter Property="Template" Value="{StaticResource CustomWizardStepTemplate}" />
    </Style>

</ResourceDictionary>
```

Override it for you wizard

```xml
    <Grid>
        <Grid.Resources>
            <ResourceDictionary>
                <ResourceDictionary.MergedDictionaries>
                    <ResourceDictionary Source="../../CustomStyles/RectangleWizardStepStyle.xaml" />
                </ResourceDictionary.MergedDictionaries>
            </ResourceDictionary>
        </Grid.Resources>

        <controls:Wizard FinishCommand="{Binding CloseCommand, ElementName=ThisWindow}" SharedContext="{Binding SharedContext,  ElementName=ThisWindow}">
            <controls:WizardStep x:Name="WelcomeStep" ViewType="{x:Type simple:WelcomeView}" BackButtonVisibility="Collapsed" />
            <controls:WizardStep x:Name="RegistrationStep" ViewType="{x:Type simple:RegistrationView}" />
            <controls:WizardStep x:Name="SummaryStep" ViewType="{x:Type simple:RegistrationSummaryView}" ForwardButtonTitle="Finish" />

        </controls:Wizard>
    </Grid>
```

### You can find sample code in **WizardDemo -> Views -> Simple -> SimpleDemoDialog.xaml** (Uncomment resources section)