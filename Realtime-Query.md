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

### Capture real-time data from the microphone
To make it easier below is a short example of a program that creates a `RealtimeQueryCommand` with audio samples coming from the microphone.

To run this example you will need `NAudio v2.0.1` package that will provide means for recording.

```csharp

class Program
{
    static BlockingCollection<AudioSamples> realtimeSource;
    static WaveInEvent waveSource;
    static int sampleRate = 5512;


    static async Task Main(string[] args)
    {
        _ = Task.Factory.StartNew(RecordMicNAudio);

        var tokenSource = new CancellationTokenSource();
        realtimeSource = new BlockingCollection<AudioSamples>();

        IModelService modelService = GetModelService(); // initialize your data source

        Console.WriteLine("Start Matching [...]");
        _ = GetBestMatchForStream(realtimeSource, modelService, tokenSource.Token);

        Console.WriteLine("Press any key to cancel.");
        Console.ReadKey();
        tokenSource.Cancel();
    }

    /**
     * Since NAudio microphone recording is based on event-driven architecture we will push
     * recorded samples into a blocking collection, that will be consumed by RealtimeQueryCommand
     * Typical producer-consumer pattern.
     */
    static void RecordMicNAudio()
    {
        Console.WriteLine($"Available devices {WaveIn.DeviceCount}. Will use device 0 for recording.");
        for(int device = 0; device < WaveIn.DeviceCount; ++device)
        {
            var capabilities = WaveIn.GetCapabilities(device);
            Console.WriteLine($"Device {device} Name {capabilities.ProductName}, Channels {capabilities.Channels}");
        }

        waveSource = new WaveInEvent();
        waveSource.DeviceNumber = 0;
        waveSource.WaveFormat = new NAudio.Wave.WaveFormat(rate: sampleRate, bits: 16, channels: 1);
        waveSource.DataAvailable += (_, e) =>
        {
            // using short because 16 bits per sample is used as input wave format
            short[] samples = new short[e.BytesRecorded / 2];
            Buffer.BlockCopy(e.Buffer, 0, samples, 0, e.BytesRecorded);
            // converting to [-1, +1] range
            float[] floats = Array.ConvertAll(samples, (sample => (float)sample / short.MaxValue));
            realtimeSource.Add(new AudioSamples(floats, string.Empty, sampleRate));
        };
        waveSource.RecordingStopped += (_, _) => Console.WriteLine("Recording stopped.");
        waveSource.BufferMilliseconds = 1000;
        waveSource.StartRecording();
    }

    /**
     * Wrapping blocking collection to an adapter that implements IAsyncEnumerable interface.
     * BlockingRealtimeCollection adapter is provided within SoundFingerprinting package.
     */
    public static async Task<double> GetBestMatchForStream(BlockingCollection<AudioSamples> audioSamples, IModelService modelService, CancellationToken token)
    {
        double seconds = await QueryCommandBuilder.Instance
            .BuildRealtimeQueryCommand()
            .From(new BlockingRealtimeCollection<AudioSamples>(audioSamples))
            .WithRealtimeQueryConfig(config =>
                 {
                     // match only those entries got at least 5 seconds of query match
                     config.ResultEntryFilter = new TrackMatchLengthEntryFilter(5d);

                     // provide a success callback that will be invoked for matches that pass the result entry filter
                     config.SuccessCallback = result =>
                     {
                         foreach (var entry in result.ResultEntries)
                         {
                             Console.WriteLine($"Successfully matched {entry.Track.Id}");
                         }
                     };

                     config.DidNotPassFilterCallback = (queryResult) =>
                     {
                         foreach (var result in queryResult.ResultEntries)
                         {
                             Console.WriteLine($"Did not pass filter {result.Track.Id}");
                         }
                     };

                     return config;
                 })
            .UsingServices(modelService)
            .Query(token);

        Console.WriteLine($"Realtime query stopped. Issued {seconds} seconds of query.");
        return seconds;
    }
}
```
Since samples are captured in an event-driven way, an adapter class `BlockingRealtimeCollection` is provided to facilitate their consumption via `IAsyncEnumerable`.

### Configuration options for RealtimeQueryCommand.


[async-enumerable]: https://docs.microsoft.com/en-us/archive/msdn-magazine/2019/november/csharp-iterating-with-async-enumerables-in-csharp-8