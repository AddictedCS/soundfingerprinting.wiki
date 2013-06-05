Milestone 6.0 future
* Add a NoSql back-end support, Redis seems to be a reasonable choice. This will be done in order to burst database query algorithm. Key-Value storage will be a perfect solution for this type of task.

***

Milestone 5.0 target
* Build neural network hashing algorithm
* Monitor performance/recognition of LSH + MinHash vs Neural Hasher

Refactor _SoundTools_ in order to separate the functionality defined there in separate demo projects. As it already contains the skeleton of below-written applications, they have to be made standalone projects for better separation of concerns.
* Imaging app
* Insert/Query fingerprints using database as a backed
* Jacquard  Similarity calculator
* Radio broadcast monitor
* Songs recognition (either through microphone or phone)

***

**Milestone 4.0 current**
* Introduce a dependency injection resolver (container) on framework level thus making _Soundfingerprinting_ a completely separate and ready-to-use library 
* Change audio proxy from _Bass_ (which frankly speaking is awesome) to _NAudio_ or similar. Reason - licencing
* Release sound fingerprinting library as a _NuGet_ package, in order for others to be able to freely use it

***

Milestone 3.0 reached
* Develop tools that will ensure that the fingerprint creation algorithm is properly implemented.
* Implement the fingerprint extraction algorithm strictly according to the theoretical basis defined by Google researchers
* Achieve near-perfect accuracy with LSH + MinHash (~99% using 10 sec snippet) using as input parameters, only hashes of the fingerprint and not the fingerprint itself.
* Adjust the parameters for fastest retrieval (and better recognition rate)
* Develop duplicates detector application using the implemented algorithm. Adjust it s.t. similar audio files are detected
* Move from _Exocortex_ to _FFTW_ (FFT algorithm). _FFTW_ is much faster.
* Split Fingerprinting algorithms into separate service classes, in order to achieve high cohesion and loose coupling between components that are responsible for building and querying the fingerprinting system
* Introduce fluent API to those services that can be configured in a multitude of different ways

***

Milestone 2.0 reached
* Allow mp3, ogg, flac files on input
* Move neural networks to _Encog_ library, _AForge.NET_ proves to be buggy
* Replace the _DirectX_, _DirectSound_ with _Unseen.Bass_
* Refactor tools for inline re-sampling, fingerprinting and hashing

***

Milestone 1.0 reached
* Implement fingerprint creation algorithm
* Find a good audio proxy which will allow read, convert, re-sample the songs (Bass)
* Implement LSH + Min Hash algorithm for hashing the fingerprints
* Write corresponding audio, image, etc. tools.

***

Milestone 0.0 reached
* Convert the input signal to WAV (PCM), 5512 Hz format
* Allow one to use .wav|.mp3 format as the input
* Time domain - frequency domain conversion using SDFT
* Implement Standard, Non-Standard Haar-wavelet decomposition
* Implement Min-Hash + LSH algorithm