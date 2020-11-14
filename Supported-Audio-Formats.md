#### What audio service is suitable for you?

Below are implementations of `IAudioService` that is used to read audio samples before fingerprinting the content.

1. `SoundFingerprintingAudioService` comes bundled with the core [SoundFingerprinting][core] library. It supports only [WAV][wav-format] files at the input. This implementation is known to [alias][aliasing] the audio signal during downsampling. Use this implementation only in testing environments. Supported in any OS. MIT licensed.

2. `FFmpegAudioService` comes bundled with [SoundFingerprinting.Emy][nuget-emy] package. Best suited for the production environment due to speed and accuracy. It provides ways to read audio from any format that is supported by [FFmpeg][ffmpeg] (that is almost any known format). It is also able to extract audio tracks directly from video files. 
To use `FFmpegAudioService` you need to have it installed on the machine that fingerprints the files:
    * Windows - [download][ffmpeg-download] FFmpeg libraries for either x64 or x86 platform. Select `4.2.2` version with `Shared` linking. Place the files alongside your executable in the following folder: `FFmpeg\bin\x64` or `FFmpeg\bin\x86`.
    * Debian - `apt-get install ffmpeg`
    * MacOS - `brew install ffmpeg`

   [SoundFingerprinting.Emy][nuget-emy] is free for non-commercial use. Please contact sergiu@emysound.com for details.

3. Deprecated `NAudioService` suitable for the Windows environment only. Available via [SoundFingerprinting.Audio.NAudio][naudio] NuGet package. Provides support for *.mp3* audio file processing. MIT licensed.

4. Deprecated `BassAudioService` available for Windows and Unix environment via [SoundFingerprinting.Audio.Bass][bass] NuGet package. Supports multiple audio formats (*.wav*, *.ogg*, *.mp3*, *.flac*). [Bass](http://www.un4seen.com) is free for non-comercial use. Installation details can be found [here](https://github.com/AddictedCS/soundfingerprinting.audio.bass).

[core]: https://www.nuget.org/packages/SoundFingerprinting
[wav-format]: https://en.wikipedia.org/wiki/WAV
[aliasing]: https://emysound.com/blog/open-source/2020/06/12/how-audio-fingerprinting-works#aliasing
[nuget-emy]: https://www.nuget.org/packages/SoundFingerprinting.Emy
[ffmpeg]: http://ffmpeg.org
[ffmpeg-download]: https://github.com/BtbN/FFmpeg-Builds/releases/download/autobuild-2020-10-31-12-32/ffmpeg-N-99816-g3da35b7cc7-win64-gpl-shared.zip
[naudio]: https://www.nuget.org/packages/SoundFingerprinting.Audio.NAudio
[bass]: https://www.nuget.org/packages/SoundFingerprinting.Audio.Bass