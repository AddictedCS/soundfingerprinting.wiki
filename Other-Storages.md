## SoundFingerprinting fingerprints storages
* `InMemoryModelService` - useful for testing and applications that don't require persistent storage. The ability to serialize the `InMemoryModelService` was added to aid testing.
* **Emy** - recommended storage. You can read more about it [here][emy-storage].
* **LMDB** - implemented by the open-source community. You can learn more about it [here][lmdb-storage].
* **Solr** - deprecated in favor of **Emy**. Source code available [here][solr-storage].
* **MSSQL** - deprecated in favor of **Emy**. Source code available [here][mssql-storage].


[emy-storage]: https://github.com/AddictedCS/soundfingerprinting/wiki/Emy-Storage
[lmdb-storage]: https://github.com/jakoss/SoundFingerprinting.Extensions.LMDB
[solr-storage]: https://github.com/AddictedCS/soundfingerprinting.solr
[mssql-storage]: https://github.com/AddictedCS/soundfingerprinting.sql