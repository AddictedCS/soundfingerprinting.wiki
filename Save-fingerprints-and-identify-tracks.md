### Save and query
#### Save
Once you've generated the fingerprints you have to store them for later retrieval.
SoundFingerprinting package comes bundled with in-memory storage that can be used for testing purposes and other small projects.
```csharp
var modelService = new InMemoryModelService();
var track = new TrackInfo("GBBKS1200164", "Skyfall", "Adele");
var fingerprints = await FingerprintCommandBuilder.Instance
                .BuildFingerprintCommand()
                .From(PathToWav)
                .Hash();

// store hashes in the database for later retrieval
modelService.Insert(track, fingerprints);
```

`InMemoryModelService` is not the only option available. 
If you are looking for a persistent storage dedicated for SoundFingerprinting fingerprints, check out [Emy][emy-storage].

#### Query
Querying the model service is done by creating a `QueryCommand` and specifying a reference to a `IModelService` with previously-stored tracks.

```csharp
string path = "query.wav";
var queryResult = await QueryCommandBuilder.Instance
                                 .BuildQueryCommand()
                                 .From(path)
                                 .UsingServices(modelService)
                                 .Query();

// iterate over the results if any  
foreach(var entry in queryResult.ResultEntries)
{  
    // output only those tracks that matched at least seconds.
    if(entry.TrackCoverageWithPermittedGapsLength >= 5d) 
    {
        Console.WriteLine("Track {entry.Track.Id} matched. Coverage: {entry.TrackCoverageWithPermittedGapsLength:0.00} seconds");
    }
}
```

Similar to fingerprinting command, you can parameterize fingerprints creation for your query.
By default, the algorithm will use `DefaultQueryConfiguration` class to configure your query command, and `SoundFingerprintingAudioService` to read samples from the provided file.
The list of query configurations is quite large, covering a wide variety of scenarios. 
Check [Query Configuration][query-configuration] page for details.
To be able to generate query fingerprints from various file formats, check [Audio Services][audio-services] page.

[query-configuration]: https://github.com/AddictedCS/soundfingerprinting/wiki/Query-Configuration
[emy-storage]: https://github.com/AddictedCS/soundfingerprinting/wiki/Emy-Storage
[audio-services]: https://github.com/AddictedCS/soundfingerprinting/wiki/Audio-Services