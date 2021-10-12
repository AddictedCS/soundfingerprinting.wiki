### Query Configuration options
By default `DefaultQueryConfiguration` class is used to provide parameters for fingerprints generation and matches.
You can amend the default config, by using the following override.
```csharp
QueryCommandBuilder.Instance
        .BuildQueryCommand()
        .From(new AudioSamples(match, "cnn", 5512))
        .WithQueryConfig(config =>
        {
            config.AllowMultipleMatchesOfTheSameTrackInQuery = true;
            config.PermittedGap = 3d;
            return config;
        })
        .UsingServices(modelService)
        .Query();
```

* `AllowMultipleMatchesOfTheSameTrackInQuery` -  a flag indicating whether the algorithm should search for multiple matches of the same track in the query. Useful when you have a long query containing the same track multiple times scattered across the query. Default is `false`.
* `PermittedGap` - A gap indicates the difference between query and target track. `ResultEntry` object contains the `Coverage.BestPath` object that describes in detail when the match occurred, including any gaps that happened along the way. `PermittedGap` defines the length in seconds of the gap to be ignored, default is `2` seconds.
* `ThresholdVotes` - Each fingerprint contains a predefined number of integers that describe it (see `HashedFingerprint.HashBins`) (by default 25 integers). Threshold votes control how many of those integers have to match to report a successful match. The higher the number the more precise the content from the query and track have to be (default = `4`). Setting ThresholdVotes to `3` will make the algorithm more lenient towards noise and disturbances.
* `YesMetaFieldsFilters` and `NoMetaFieldsFilters` - at times you may want to have a secondary filter applied on the returned result entries, driven by the requirements of your application. For example, you may want to match only tracks annotated with `Region = "USA"`. To do so, set the region identifier on `TrackInfo` object when it is inserted in the data store (use `TrackInfo.MetaFields` property). Then, at query time, pass `YesMetaFieldsFilters` with corresponding key-value pairs.

#### Advanced configuration options
* `Stride` - similar to `FingerprintConfiguration`, it defines the stride between two consecutive fingerprints. You don't have to use the same stride when inserting and querying. It is better to use a randomized query stride to minimize the probability of unlucky alignments between query and target track. Default query stride: `IncrementalRandomStride(256, 512)`.
* `FrequencyRange` - frequency range to consider for audio fingerprints (default: `318-2000` Hz). The same frequency range have to be used when generating fingerprints for insert and query for the algorithm to be able to cross-match them.

