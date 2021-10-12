## Realtime Query

Oftentimes the source of the query generates real-time data: broadcast, stream, microphone, etc.
This sets additional challenges in correct striding and managing realtime matches that continue in the next query.

To handle this uses cases a special query command has been developed: `RealtimeQueryCommand`.
It accepts an [IAsyncEnumerable][async-enumerable] that continuously feeds the algorithm with data to fingerprint and query.

Below is a short example of how to create realtime query command:

```csharp
public void StartQueryingFromFiles(IAsyncEnumerable<string> files, CancellationToken token)
{
    _ = QueryCommandBuilder.Instance
        .BuildRealtimeQueryCommand()
        .From(files)
        .WithRealtimeQueryConfig(config =>
        {
            // provide a success callback that will be invoked for matches that pass result entry filter
            config.SuccessCallback = result =>
            {
                foreach (var entry in result.ResultEntries)
                {
                    Console.WriteLine($"Successfully matched {entry.Track.Id}");
                }
            };

            // configure result entry filter
            config.ResultEntryFilter = new TrackMatchLengthEntryFilter(5d);
            return config;
        })
        .Query(token);
}
```
This will start a query that will continue until the cancellation token is not invoked.
The list of files that are asynchronously fed to the `RealtimeQueryCommand` is provided via the `IAsyncEnumerable` interface.

Similarly, you can provide the list of already downsampled `AudioSamples`. 
Make sure the audio samples adhere to the format required by the algorithm: mono audio, sampled at 5512 Hz.

Notice how we pass a `SuccessCallback` to capture successful matches and `ResultEntryFilter` to filter false positives. 

To make it easier below is a short example of a program that creates a `RealtimeQueryCommand` with audio samples comming from the microphone.




[async-enumerable]: https://docs.microsoft.com/en-us/archive/msdn-magazine/2019/november/csharp-iterating-with-async-enumerables-in-csharp-8