Simply call `IStakhanoviseSetup.DisableAppMetricsMonitoring()` during setup:

```csharp
await Stakhanovise
	.CreateForTheMotherland()
	.SetupWorkingPeoplesCommittee(setup => 
	{
		setup.DisableAppMetricsMonitoring();
	})
	.StartFulfillingFiveYearPlanAsync();
```
*Note*: when disabled, the related DB assets setup will also be skipped.