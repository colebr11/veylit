# Now Playing priority

Implemented in `IslandModel.compactKind` in `src/Models.swift`.

When music is playing in Spotify or another Now Playing source, the collapsed island shows artwork and the waveform ahead of the focus timer. The timer keeps running and stays accessible from Focus. When playback pauses or stops, the timer returns.

The regression checks in `tests/ActivitiesTests.swift` cover playback, pause, resume and stop with a running timer.
