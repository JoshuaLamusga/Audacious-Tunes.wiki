## Using the API
### Wave support
Canonical WAV files (no encodings) can be imported, exported, or directly appended to an existing file. Files can be saved in mono or stereo with a custom sampling rate and bit depth. Wave data is exposed in the Wav object as a List<int> that can easily be manipulated.

### Generation
Audacious Tunes can generate noise, silence, or stable/shifting tones in a specific waveform.

### Modification
Mixing sets of samples with a bias and setting or shifting the volume is supported.

### Utilities
You can calculate the number of samples or time based on other properties of the wave file, which can be used fto specify generation or modification in time.

It supports generating stable and shifting frequencies of the popular waveforms, mixing samples, and changing panning and volume of stereo tracks.