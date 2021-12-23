## Real-time Query

Frequently the source of the query generates real-time data: broadcast, stream, microphone, etc.
This sets additional challenges in correct striding and managing real-time matches that continue in the upcoming query.

To handle this uses cases, a special query command has been developed: `RealtimeQueryCommand`.
It accepts an [IAsyncEnumerable][async-enumerable] that continuously feeds the algorithm with data to fingerprint and query.

Below is a short example of how to create real-time query command:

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
                    Console.WriteLine($"Successfully matched {entry.TrackId}");
                }
            };

            // configure result entry filter
            config.ResultEntryFilter = new TrackMatchLengthEntryFilter(5d);
            return config;
        })
        .Query(token);
}
```
This will start a query that will continue until the cancellation token is invoked.
The list of files that are asynchronously fed to the `RealtimeQueryCommand` is provided via the `IAsyncEnumerable` interface.

Similarly, you can provide the list of already downsampled `AudioSamples`. 
Make sure the audio samples adhere to the format required by the algorithm: mono audio, sampled at 5512 Hz.

Notice how we pass a `SuccessCallback` to capture successful matches and `ResultEntryFilter` to filter false positives. 

To view an example of real-time query command that consumes samples captured over the microphone lead to [this][realtime-query-microphone] page.

To query a real-time broadcast stream navigate to the following page: [Realtime Query Broadcast][realtime-query-broadcast-wiki-page].

To learn more about real-time query configuration options navigate to the following page: [Realtime query configuration options][realtime-query-configuration].

[realtime-query-broadcast-wiki-page]: https://github.com/AddictedCS/soundfingerprinting/wiki/Realtime-Query-Broadcast
[realtime-query-microphone]: https://github.com/AddictedCS/soundfingerprinting/wiki/Realtime-Query-Microphone
[realtime-query-configuration]: https://github.com/AddictedCS/soundfingerprinting/wiki/Realtime-Query-Configuration
[async-enumerable]: https://docs.microsoft.com/en-us/archive/msdn-magazine/2019/november/csharp-iterating-with-async-enumerables-in-csharp-8