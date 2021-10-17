## Querying from the broadcasted stream

In order to generate queries from a real-time stream, you need [SoundFingerprinting.Emy][emy-nuget], which is free for non-commercial use.
Realtime streams are typical radio broadcasts available over the web.
Here is an example of CNN radio that you can listen to online: https://tunein.streamguys1.com/cnn-new

Using a real-time stream as your query source gives the opportunity to monitor the stream 24/7.

Below is an example of how you can generate a real-time query command referencing CNN stream.

```csharp
public void StartQueryingRealtimeSource(IModelService modelService, CancellationToken cancellationToken)
{
    var ffmpegService = new FFmpegAudioService();
    string url = "https://tunein.streamguys1.com/cnn-new";
    
    // queries will be generated continuously, every 60 seconds until the cancellation token is canceled.
    var source = ffmpegService.ReadMonoSamplesFromSource(url, sampleRate: 5512, seconds: 60, cancellationToken);

    _ = QueryCommandBuilder.Instance
        .BuildRealtimeQueryCommand()
        .From(source)
        .WithRealtimeQueryConfig(config =>
        {
            config.ResultEntryFilter = new TrackMatchLengthEntryFilter(5d);
            config.SuccessCallback = result => Console.WriteLine($"Found {result.ResultEntries.Count()} matches");
            config.ErrorCallback = (exception, _) => Console.WriteLine($"An exception occured while querying the data source: {exception.Message}");
            config.RestoredAfterErrorCallback = () => Console.WriteLine("Query connection re-established");
            config.DidNotPassFilterCallback = result => Console.WriteLine($"Found {result.ResultEntries.Count()} matches, but they did not pass result entry filter.");
            return config;
        })
        .Intercept(hashes =>
        {
             Console.WriteLine($"Querying the source with hashes captured at {hashes.RelativeTo:O} with length {hashes.DurationInSeconds:0.00}");
             return hashes;
         })
        .UsingServices(modelService)
        .Query(cancellationToken);
}
```

Things to understand:
* The data source with tracks is provided by `IModelService`. Available sources listed [here][other-storages].
* Queries will be generated every 60 seconds, after getting captured from the source stream.
* The query thread will continue until the cancellation token is not canceled.
* Matches will be relative to the `DateTime.UtcNow`, to be able to correctly identify the match time relative to the universal time.

To learn more about how to configure FFmpegAudioService read [here][audio-services]. 
To learn more about available configuration options for the real-time query read [here][realtime-query-config].

[emy-nuget]: https://www.nuget.org/packages/SoundFingerprinting.Emy
[audio-services]: https://github.com/AddictedCS/soundfingerprinting/wiki/Audio-Services
[realtime-query-config]: https://github.com/AddictedCS/soundfingerprinting/wiki/Realtime-Query-Configuration
[other-storages]: https://github.com/AddictedCS/soundfingerprinting/wiki/Other-Storages