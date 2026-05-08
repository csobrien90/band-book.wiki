## Application Overview

BandBook is a web-based audio tool designed for musicians who learn and work by ear. It enables users to study recordings, create and organize markers, loop segments, and break down songs for transcription, practice, and collaboration. BandBook is mobile-friendly and works offline, allowing users to access and use their materials anywhere without relying on a connection. At its core, BandBook combines an interactive audio player with a flexible marker system, allowing users to treat audio as structured, navigable data rather than a linear track.

## Technical Approach

BandBook is built entirely with modern web standards using vanilla HTML, CSS, and JavaScript (ES6+). The application follows an object-oriented design, with type safety enforced through JSDoc annotations. The system is local-first: all user data is stored in the browser using IndexedDB. This allows the application to function without a backend, provides fast access to large audio files, and enables full data portability through import/export.


## Resources

- [Live Application](https://bandbook.app)
- [Repository](https://github.com/csobrien90/band-book)