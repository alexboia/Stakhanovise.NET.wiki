Replacing the built-in writer requires you to:

- Implement the [`IAppMetricsMonitorWriter`](https://github.com/alexboia/Stakhanovise.NET/blob/master/LVD.Stakhanovise.NET.Interfaces/Processor/IAppMetricsMonitorWriter.cs) interface;
- Register it with Stakhanovise to enable its usage.

#### Implementing a custom writer

There is only one method which needs to be implemented: 
`IAppMetricsMonitorWriter.WriteAsync(string processId, IEnumerable<AppMetric> appMetrics)`. 

Where:
- `processId` is the identifier of the currently running Stakhanovise instance;
- `appMetrics` is the list of metrics objects to be written (see [`AppMetric` class](https://github.com/alexboia/Stakhanovise.NET/blob/master/LVD.Stakhanovise.NET.Interfaces/Model/AppMetric.cs)).

The return value should be the number of entries actually written.

#### Registering the custom writer

There is a dedicated setup sub-flow for configuring the application metrics monitor writer, 
that can be entered by calling `IStakhanoviseSetup.SetupAppMetricsMonitorWriter()`, 
which needs an `Action<IAppMetricsMonitorWriterSetup>` as a parameter.

You can then use the `IAppMetricsMonitorWriterSetup.UseWriter()` 
or `IAppMetricsMonitorWriterSetup.UseWriterFactory()` method 
to register the custom writer:

```csharp
await Stakhanovise
	.CreateForTheMotherland()
	.SetupWorkingPeoplesCommittee(setup => 
	{
		setup.SetupAppMetricsMonitorWriter(writerSetup => 
		{
			writerSetup.UseWriter(new MyCustomMetricsWriter());
		});
	})
	.StartFulfillingFiveYearPlanAsync();
```