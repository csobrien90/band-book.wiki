## Data Model

Because this application is local first, the data model is a JSON object that is stored in IndexedDB. The data is saved across five object stores: books, songs, songSrcs, markers, and theme. An example of the full schema - as represented by the exported BandBook JSON - details the object relationships:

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
        },
        {
          id: "d4a65820-0c88-4b08-b903-dd0f78b1defc",
          time: 203.4536230872627,
          title: "Trombone solo"
        },
        {
          id: "4eb2572d-4a33-439a-9644-614a3109a776",
          time: 251.92866364162725,
          title: "Tenor solo"
        },
        {
          id: "87bfde78-91a0-410b-8719-68b2430026d5",
          time: 303.1979923051014,
          title: "Keys solo"
        },
        {
          id: "1ac656fa-989c-476c-b7a0-c1411782e12f",
          time: 348.71242533063355,
          title: "Bass solo"
        },
        {
          id: "a065e68e-6f61-4946-93ce-122d07fd545e",
          time: 398.6747529346439,
          title: "Collective improvisation"
        },
        {
          id: "5bf14ebd-e5ea-42e3-965c-ca065c78f35a",
          time: 445.2672679594991,
          title: "Transition between tunes"
        },
        {
          id: "9c692448-8d7d-4a77-a48c-8836d9ff6930",
          time: 493.0180145430165,
          title: "Cold Duck Time"
        },
        {
          id: "1126e6e7-81e8-40eb-bcc1-6d0a60e3570d",
          time: 1004.9271188323595,
          title: "Improvised tune"
        },
        {
          id: "ae025e2b-d39a-4555-9285-60bbe8a1ce31",
          time: 1163.1908672833088,
          title: "Trombone solo"
        },
        {
          id: "86e24ff8-de43-47e1-a93e-1a5d404a2393",
          time: 1254.5754623336595,
          title: "Piano solo"
        }
      ],
	  src: "data:audio/x-m4a;base64,..."*
    }, ...
  ]
}
```

**The song sources are stored as ArrayBuffers in a separate `songSrcs` object store to avoid bloating the main `songs` object store and improve performance during metadata sync processes. During export, the song sources are converted to base64 strings and stored in the `src` property of each song object.*

## Classes

- BandBook
- Marker
- MarkerList
- Modal
- Notification
- Player
- SegmentManager
- SettingsManager
- Song
- SyncManager
- Workspace

## Functions

/**
 * Returns a readable time string given a number of seconds
 * @param {number} seconds 
 * @returns {string} formattedTime (HH:MM:SS)
 */
secondsToFormattedTime = (seconds) => {...}


/**
 * Returns the number of seconds given a formatted time string
 * @param {string} formattedTime
 * @returns {number} seconds
*/
formattedTimeToSeconds = (formattedTime) => {...}


/**
 * Converts an AudioBuffer to a Blob
 * @param {AudioBuffer} audioBuffer
 * @param {string} type
 * @returns {Blob}
 */
audioBufferToBlob = (audioBuffer, type) => {...}


Additionally used in audioBufferToBlob:

encodeWAV, floatTo16BitPCM, writeString
