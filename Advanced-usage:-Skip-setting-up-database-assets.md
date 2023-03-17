Simply call `IStakhanoviseSetup.DontSetupBuiltInDbAssets()` during setup:

```csharp
await Stakhanovise
	.CreateForTheMotherland()
	.SetupWorkingPeoplesCommittee(setup => 
	{
		setup.DontSetupBuiltInDbAssets();
	})
```