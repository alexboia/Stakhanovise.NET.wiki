Replacing the built-in writer requires you to:

- Implement the [`IExecutionPerformanceMonitorWriter`](https://github.com/alexboia/Stakhanovise.NET/blob/master/LVD.Stakhanovise.NET.Interfaces/Processor/IExecutionPerformanceMonitorWriter.cs) interface
- Register it with Stakhanovise to enable its usage.

#### Implementing a custom writer

There is only one method which needs to be implemented: 
`IExecutionPerformanceMonitorWriter.WriteAsync( string processId, IEnumerable<TaskPerformanceStats> executionTimeInfoBatch )`. 

Where:
- `processId` is the identifier of the currently running Stakhanovise instance;
- `executionTimeInfoBatch` is a batch of performance monitoring stats to be written (see [`TaskPerformanceStats` class](https://github.com/alexboia/Stakhanovise.NET/blob/master/LVD.Stakhanovise.NET.Interfaces/Model/TaskPerformanceStats.cs)).

The return value should be the number of entries actually written or updated.

#### Registering the custom writer

There is a dedicated setup sub-flow for configuring the execution performance monitor writer, 
that can be entered by calling `IStakhanoviseSetup.SetupPerformanceMonitorWriter()`, 
which needs an `Action<IExecutionPerformanceMonitorWriterSetup>` as a parameter.

You can then use the `IExecutionPerformanceMonitorWriterSetup.UseWriter()` 
or `IExecutionPerformanceMonitorWriterSetup.UseWriterFactory()` method 
to register the custom writer:

```csharp
await Stakhanovise
	.CreateForTheMotherland()
	.SetupWorkingPeoplesCommittee(setup => 
	{
		setup.SetupPerformanceMonitorWriter(writerSetup => 
		{
			writerSetup.UseWriter(new MyCustomMetricsWriter());
		});
	})
	.StartFulfillingFiveYearPlanAsync();
```