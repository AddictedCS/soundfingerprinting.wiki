### Summary
Welcome to the Sound Fingerprinting Wiki!
### Audio Services
SoundFingeprinting framework provides 2 integrations with audio libraries:
* [SoundFingerprinting.Audio.NAudio](https://www.nuget.org/packages/SoundFingerprinting.Audio.NAudio), via <code>NAudioService</code> class
* [SoundFingerprinting.Audio.Bass](https://www.nuget.org/packages/SoundFingerprinting.Audio.Bass), via <code>BassAudioService</code> class.

NAudio comes as the default library, mainly because of the licensing concerns. Bass is a more advanced and reliable counterpart, though its not free. Please check their [homepage](http://www.un4seen.com) before using it. In case you have Bass registration key you can specify it in SoundFingerprinting framework by adding them in your application configuration file:

```xml
<configuration>
  <configSections>
    <section name="BassConfigurationSection" type="SoundFingerprinting.Audio.Bass.BassConfigurationSection, SoundFingerprinting.Audio.Bass" />
  </configSections>

  <BassConfigurationSection email = "email" registrationKey = "registration-key" />
</configuration>
```
### Storages
SoundFingerprinting provides 3 storages for your needs:
* InMemoryModelService - default one, non-persistent storage
* [SoundFingerprinting.SQL](https://www.nuget.org/packages/SoundFingerprinting.SQL) - via <code>SqlModelService</code> class
* [SoundFingerprinting.MongoDb](https://www.nuget.org/packages/SoundFingerprinting.MongoDb) - via <code>MongoDbModelService</code> class.

MongoDb is still in pre-release phase. Major changes has to be implemented for it as currently it is incredibly slow in comparison to good old MSSQL engine.

