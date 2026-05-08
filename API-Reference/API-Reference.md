## Data Model

BandBook is a local-first application. All user data is stored in the browser using IndexedDB and can be exported as a single JSON object.

Data is organized across the following object stores:

* `books`
* `songs`
* `songSrcs`
* `markers`
* `settings`
* `tags`

The exported JSON represents a portable view of this data, with relationships between songs and markers embedded.

## Example Schema

```javascript
{
  id: "a17b352f-1a4b-4bd9-a9f9-002cc358defc",
  songs: [
    {
      slug: "worldfest.m4a",
      title: "WorldFest 2024",
      srcType: "audio/x-m4a",
      composer: "Various",
      tempo: 120,
      key: "C",
      timeSignature: "4/4",
      notes: "A quintet of Louisville Jazz Initiative musicians perform at WorldFest 2024",
      markers: [
        {
          id: "85a3f956-3a0b-45e1-bbf9-8da814ac8dcb",
          time: 163.471309039939,
          title: "Pass the Peas",
          notes: "A funky tune by James Brown"
        }
      ],
      src: "data:audio/x-m4a;base64,..."
    }
  ]
}
```

Song audio sources are stored as `ArrayBuffer`s in a separate `songSrcs` object store to avoid bloating the primary `songs` store and to improve performance during metadata operations.

During export, audio data is converted to base64 and included in the `src` field for portability.

## Core Classes

* `BandBook` — Root application controller
* `Song` — Represents a single audio track and its metadata
* `Marker` — Represents a timestamped annotation within a song
* `MarkerList` — Manages collections of markers for a song
* `Player` — Handles audio playback and interaction
* `SegmentManager` — Manages loopable segments derived from markers
* `Workspace` — Coordinates rendering of the active song and UI
* `SyncManager` — Handles persistence and data loading/saving
* `SettingsManager` — Manages user preferences and configuration
* `Modal` — UI component for dialogs
* `Notification` — UI component for user feedback

## Utility Functions

### `secondsToFormattedTime(seconds)`

Converts a number of seconds into a formatted time string.

```javascript
secondsToFormattedTime(seconds: number): string
```

Returns a string in `HH:MM:SS` format.

### `formattedTimeToSeconds(formattedTime)`

Converts a formatted time string into seconds.

```javascript
formattedTimeToSeconds(formattedTime: string): number
```

### `audioBufferToBlob(audioBuffer, type)`

Converts an `AudioBuffer` into a downloadable `Blob`.

```javascript
audioBufferToBlob(audioBuffer: AudioBuffer, type: string): Blob
```

This function relies on helper utilities:

* `encodeWAV`
* `floatTo16BitPCM`
* `writeString`
