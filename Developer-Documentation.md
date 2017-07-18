## Features to Add
Audacious Tunes is a rewrite of a larger project called "music synthesis test", which isn't a project worth sharing. However, there are lots of features to port over.

### Generation
- Echo with space between echoes and a feedback decay factor (if any).
- Karplus-Strong algorithm to generate a guitar-like pluck out of a waveform over time.
- Tone that shifts from pitch A to B over time.
- Tone that shifts back-and-forth between pitch A and B over time X times.
- Tone that shifts between pitch A and B, then resets over time X times.
- Tone made out of a waveform repeated over time.
- Tone made with a sinusoidal equation.
- Utility to interpolate between two or more pitch values over time.
- Utility to convert between Hz and musical pitches and compute harmonics.

### Modification
- Setup the modifying operations: volume and panning. Modifications will change the chosen setting.
- Auto-amplify max samples so all samples are increased in volume with the loudest at max amplitude.
- Auto-amplify avg samples so all samples are increased in volume until the average amplitude is the max possible.
- Auto-shift samples so all samples center around amplitude 0 for max possible range.
- Truncate to round all samples to the nearest multiple of N.
- Utility that shifts from value A to B over time with a modification operation.
- Utility that shifts back-and-forth from value A to B over time X times with a modification operation.
- Utility that shifts between value A to B, then resets over time X times with a modification operation.
- Invert the amplitude of all samples.
- Set a maximum or minimum limit to the value of each sample.
- Fade out/in from one set of samples to another.
- Reverse the order of all samples in all channels.
- Swap channels
- Pitch-shifting not preserving time, and vice-versa
- Volume envelope with attack, decay, sustain, and release.
- Wave shaping using a set of samples to distort another set in the time domain. This works by iterating through each value in samples2 and finding what fraction it represents in time (such as 0%, the beginning of samples1, or 100%, the end). The corresponding sample value at that point in time is then copied to a new list of samples, and the loop continues generating the time-deformed wave, after which it is returned.

### Utilities
- Convert samples in one range to another range. 50 in range 1-100 to range 1-1000 becomes 500.  
- Calculate frequency, time, or the number of samples based on known frequency, time, or number of samples.  
- Calculate the max or average amplitude of a set of samples.  
- Calculate the relative decibel loudness of a set of samples based on absolute amplitude.  
- Calculate the nth harmonic or overtone of the given frequency.
- Calculate the average frequency from a set of samples.
- Calculate a range of frequencies at a specific time or range of times from a set of samples.
- Calculate the amplitude offset by computing the average of all samples to show the bias.
- Interpolate a number or set of numbers from one value to another with a given bias or number of samples.
- Interpolate a number or set of numbers between two values X times with a given bias or number of samples.
- Interpolate a number or set of numbers between any number of values X times with a given bias or number of samples.
- Convert samples to and from the frequency domain.

### Music
- Create a note class that can store a list of effects to apply and whether those effects override track effects or not. Note classes can be loaded/saved.
- Create a track class that can store a list of sound IDs and notes in time with global track effects to playback. Tracks can be directly concatenated with global effects applied. Tracks can be loaded/saved.

## Road Map
- The Discrete Fast-fourier transform needs to be used to convert between the time and frequency domains so that pitch and time can be changed without affecting each other, among other uses. Many advanced features depend on this.
- Comb filters, bass / treble, and similar filters will be added after the DFFT transform can be successfully implemented.