## Realtime configuration options
`RealtimeQueryCommand` can be configured similar to `QueryCommand`, as it supersedes the number of available [options][query-configuration-options] for configuration. Below are listed additional options that you may want to fine-tune for your application.

* `SuccessCallback` - success callback invoked when a match is detected.
* `ResultEntryFilter` - filters query results before they are emitted in the `SuccessCallback`.
  * `TrackMatchLengthEntryFilter` - filters all entries those `TrackCoverageWithPermittedGapsLength` is shorter than the threshold.
  * `TrackRelativeCoverageLengthEntryFilter` - filters all entries those `TrackRelativeCoverage` is shorter than the threshold.
* `DidNotPassFilterCallback` - callback invoked for those entries that did not pass the `ResultEntryFilter` (default no op).
* `ErrorCallback` - callback invoked on an error. The command will continue to execute even when an error occurs. To alert the developer this callback will be invoked.
* `RestoredAfterErrorCallback` - when the command recovers from an error, restore callback will be invoked.

There are more properties marked with **Experimental** flag. Those are not listed here and are subject to change in the future.

[query-configuration-options]: https://github.com/AddictedCS/soundfingerprinting/wiki/Query-Configuration