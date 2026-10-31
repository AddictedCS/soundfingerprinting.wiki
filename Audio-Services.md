## Decoding various audio/video formats
The `SoundFingerprinting` library decodes audio samples (or video frames) from the underlying media file as the first step in the processing pipeline. It has to extract `AudioSamples` for audio fingerprints (or `Frames` for video fingerprints).

The decoding is done by instances of the following interfaces that you can specify in the `UsingServices` method overload during fingerprint creation or querying:
* `IAudioService` - used for audio fingerprinting.
  * `SoundFingerprintingAudioService`
  * `FFmpegAudioService`
  * `NAudioService` (deprecated, separate package)
  * `BassAudioService` (deprecated, separate package)
* `IVideoService` - used for video fingerprinting.
  * `FFmpegAudioService`
* `IMediaService` - used for both audio and video fingerprinting.
  * `FFmpegAudioService`
* `IRealtimeMediaService` - used by the [realtime query command](Realtime-Query-Command) to read a stream URL in chunks.
  * `FFmpegAudioService`

If neither of these implementations meets your requirements (i.e., none of the classes can decode file formats specific to your use case), you can implement your own class and use it in the processing pipeline.

## What service is suitable for you?

1. `SoundFingerprintingAudioService` comes bundled with the core [SoundFingerprinting][core] library. It supports only [WAV][wav-format] files at the input. This implementation is known to [alias][aliasing] the audio signal during downsampling. You can use this implementation only in testing environments. It is supported in any OS and is MIT-licensed.

2. `FFmpegAudioService` comes bundled with [SoundFingerprinting.Emy][nuget-emy] package. `FFmpegAudioService` is also the only currently supported service that can be used to read video files, providing the ability to [fingerprint video frames][video-fingerprinting-wiki-page] and audio samples.
Best suited for the production environment due to speed and accuracy. It provides ways to read audio from any format that is supported by [FFmpeg][ffmpeg] (that is almost any known format). It is also able to extract audio tracks directly from video files, and to read live streams (HLS, Icecast, RTMP, MPEG-TS, RTSP) chunk by chunk for the [realtime query command](Realtime-Query-Command). `FFmpegAudioService.SupportedFormats` lists the demuxers of the FFmpeg build that was loaded. 
To use `FFmpegAudioService` you need to have it installed on the machine that fingerprints the files:
    * Windows - download the FFmpeg *shared* build for x64 that matches the version matrix below from [gyan.dev][ffmpeg-download-windows] and place the DLLs alongside your executable in the folder `FFmpeg\bin\x64`. For `SoundFingerprinting.Emy` 14.x, 15.x and 16.x that is an 8.x build; for 17.x it is a 9.x build. Use the *full* shared build: it includes libsoxr, which `FFmpegAudioService` requires for resampling.
    * Debian 12 - `apt-get install ffmpeg` (only supported with `SoundFingerprinting.Emy` v9.x)
    * Debian 11 - `apt-get install ffmpeg` (only supported with `SoundFingerprinting.Emy` v8.x)
    * Alpine - `apk add ffmpeg` (verify with `ffmpeg --version` which version is installed).
    * MacOS - `FFmpegAudioService` resamples with the SoXR engine, so the FFmpeg build must include `libsoxr`. The Homebrew core `ffmpeg` (9.x) and `ffmpeg@8` formulae no longer include it, so for current versions build FFmpeg from the [homebrew-ffmpeg](https://github.com/homebrew-ffmpeg/homebrew-ffmpeg) tap:
      * `SoundFingerprinting.Emy` v17.x (FFmpeg 9):
        ```bash
        brew uninstall --force ffmpeg   # only if the core formula is installed
        brew tap homebrew-ffmpeg/ffmpeg
        brew trust homebrew-ffmpeg/ffmpeg
        brew install homebrew-ffmpeg/ffmpeg/ffmpeg --with-libsoxr
        ffmpeg -buildconf | grep -c soxr   # must print 1
        ```
      * `SoundFingerprinting.Emy` v14.x, v15.x, v16.x (FFmpeg 8): there is no Homebrew formula with `libsoxr` for FFmpeg 8 any more. Keep an existing `ffmpeg` 8.0.x keg if you have one, or upgrade to v17.x.
      * Install ffmpeg@7 for `SoundFingerprinting.Emy` v12.x, v13.x (still includes libsoxr)
      * Install ffmpeg@6 for `SoundFingerprinting.Emy` v10.x, v11.x (still includes libsoxr)
      * Install ffmpeg@5 for `SoundFingerprinting.Emy` v9.x
      * Install ffmpeg@4 for `SoundFingerprinting.Emy` v8.x

   [SoundFingerprinting.Emy][nuget-emy] is free for non-commercial use. Please contact sergiu@emysound.com for details. Please follow the below version matrix.

| SoundFingerprinting  | SoundFingerprinting.Emy | FFmpeg |
| ---- | ------ |-----|
| 17.x  | 17.x    | 9.x |
| 14.x, 15.x, 16.x  | 14.x, 15.x, 16.x    | 8.x |
| 12.x, 13.x  | 12.x, 13.x    | 7.x |
| 10.x, 11.x | 10.x, 11.x   | 6.x |
| 9.x  | 9.x    | 5.x |
| 8.x  | 8.x    | 4.x |

3. Deprecated `NAudioService` suitable for the Windows environment only. Available via [SoundFingerprinting.Audio.NAudio][naudio] NuGet package. Provides support for *.mp3* audio file processing. MIT licensed.

4. Deprecated `BassAudioService` available for Windows and Unix environment via [SoundFingerprinting.Audio.Bass][bass] NuGet package. Supports multiple audio formats (*.wav*, *.ogg*, *.mp3*, *.flac*). [Bass](http://www.un4seen.com) is free for non-comercial use. Installation details can be found [here](https://github.com/AddictedCS/soundfingerprinting.audio.bass).

[core]: https://www.nuget.org/packages/SoundFingerprinting
[wav-format]: https://en.wikipedia.org/wiki/WAV
[aliasing]: https://emysound.com/blog/open-source/2020/06/12/how-audio-fingerprinting-works#aliasing
[nuget-emy]: https://www.nuget.org/packages/SoundFingerprinting.Emy
[ffmpeg]: http://ffmpeg.org
[ffmpeg-download-windows]: https://github.com/GyanD/codexffmpeg/releases
[ffmpeg-download-v4]: https://github.com/GyanD/codexffmpeg/releases/tag/4.4.1
[ffmpeg-download-v5]: https://github.com/GyanD/codexffmpeg/releases/tag/5.1.2
[ffmpeg-download-v6]: https://github.com/GyanD/codexffmpeg/releases/tag/6.0
[ffmpeg-direct-link-v4]: https://github.com/GyanD/codexffmpeg/releases/download/4.4.1/ffmpeg-4.4.1-full_build-shared.7z
[ffmpeg-direct-link-v5]: https://github.com/GyanD/codexffmpeg/releases/download/5.1.2/ffmpeg-5.1.2-full_build-shared.7z
[ffmpeg-direct-link-v6]: https://github.com/GyanD/codexffmpeg/releases/download/6.0/ffmpeg-6.0-full_build-shared.7z
[naudio]: https://www.nuget.org/packages/SoundFingerprinting.Audio.NAudio
[bass]: https://www.nuget.org/packages/SoundFingerprinting.Audio.Bass
[video-fingerprinting-wiki-page]: https://github.com/AddictedCS/soundfingerprinting/wiki/Video-Fingerprints