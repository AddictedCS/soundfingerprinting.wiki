## How to insert a list of tracks into Emy storage.

First thing, you need to start [Docker][emy-docker] container for Emy.
```bash
docker run -d -v local-directory:/app/data -p 3399:3399 -p 3340:3340 addictedcs/soundfingerprinting.emy:7.4.24-community
```
Note that we are mapping `local-directory` to a directory inside the container. This is done in order to have a persistent local directory with fingerprints that you can access even after removing the container or upgrading to a new version of Emy.

Once it is started you can access the dashboard on the following address: http://localhost:3340.

Below program will insert a list of tracks from the specified directory into _Emy_. Please note that it uses [SoundFingerprinting.Emy][emy-nuget].

Create new .NET Core app.
```bash
dotnet new console -f netcoreapp3.1 -n Emy.Test
```
To install the NuGet package, navigate into the project directory `cd Emy.Test` and use the following command:

```bash
dotnet add package SoundFingerprinting.Emy
```
Copy the following program into `Program.cs`.
```csharp
namespace Emy.Test
{
    using System;
    using System.IO;
    using System.Threading.Tasks;
    using SoundFingerprinting.Audio;
    using SoundFingerprinting.Builder;
    using SoundFingerprinting.Data;
    using SoundFingerprinting.Emy;

    class Program
    {
        private static readonly EmyModelService ModelService = EmyModelService.NewInstance("localhost", 3399);
        private static readonly IAudioService AudioService = new FFmpegAudioService();
        
        static async Task Main(string[] args)
        {
            if (args.Length < 1)
            {
                Console.WriteLine("Specify directory for inserting data");
                return;
            }
            
            
            var directory = args[0];
            foreach (string file in Directory.GetFiles(directory))
            {
                if (ModelService.ReadTrackById(file) != null)
                {
                    Console.WriteLine($"We've already inserted {file}. Skipping.");
                    continue;
                }
                
                var track = new TrackInfo(file, Path.GetFileNameWithoutExtension(file), string.Empty);
                var hashes = await FingerprintCommandBuilder
                    .Instance
                    .BuildFingerprintCommand()
                    .From(file)
                    .UsingServices(AudioService)
                    .Hash();

                ModelService.Insert(track, hashes);
                Console.WriteLine($"Inserted {file} with {hashes.Count} fingerprints.");
            }
        }
    }
}

```

Compile the project (from the same Emy.Test directory).
```bash
dotnet clean -c Release && dotnet build -c Release
```

Now you ready to run it. Specify directory with files as a program argument.
```bash
cd bin/Release/netcoreapp3.1
dotnet Emy.Test.dll <PATH_TO_DIRECTORY_WITH_AUDIO_FILES>
```

You can navigate into Tracks tab in http://localhost:3340 and check if the files are getting inserted.

### FAQ
We are using `FFmpegAudioService` in this example since it's the best decoding and downsampling implementation. For those who don't know [ffmpeg][ffmpeg] is an external library that has to be installed on the running machine. Installation steps can be found [here][ffmpeg-install].

## How to Query
Similar to insertion, in order to query you can use the following code snippet.

```csharp
static async Task Query(string pathToQueryFile)
{
    var result = await QueryCommandBuilder.Instance
        .BuildQueryCommand()
        .From(pathToQueryFile)
        .UsingServices(ModelService, AudioService)
        .Query();

    if (result.ContainsMatches)
    {
        foreach (var entry in result.ResultEntries)
        {
            if (entry.Confidence > 0.3)
            {
                Console.WriteLine($"Found {entry.Track.Id} with coverage {entry.RelativeCoverage}");
                Console.WriteLine($"Query match starts at: {entry.QueryMatchStartsAt:0.00}");
                Console.WriteLine($"Track match starts at: {entry.TrackMatchStartsAt:0.00}");

                ModelService.RegisterMatches(new []{entry}, new Dictionary<string, string>());
            }
        }
    }
}
```

Note how we register the match by calling `RegisterMatches`. This will persist match information in Emy storage. Navigate to http://localhost:3340 Matches tab to view latest query matches.

[emy-docker]: https://hub.docker.com/repository/docker/addictedcs/soundfingerprinting.emy
[emy-nuget]: https://www.nuget.org/packages/SoundFingerprinting.Emy
[ffmpeg]: https://ffmpeg.org
[ffmpeg-install]: https://github.com/AddictedCS/soundfingerprinting/wiki/Supported-Audio-Formats