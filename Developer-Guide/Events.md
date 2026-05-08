## Events


## Loading State

There is one, global loading state. It is triggered by adding the `bandbook-loading` class to any element inside the `<body>`. The following actions/user interactions will trigger the loading state:

- Initial page load (loading class on the `<main>` element in the `index.html` file)
- Adding a song and/or loading the player (especially on first load when the waveform is generated)
- Segment actions using Web Audio API (e.g. download segment, make new song from segment, delete segment, etc.)


## Error Handling

One way or another, errors should all be handled gracefully; that is, errors should be caught and actionable messages should be displayed to the user. The entire BandBook class instantiation is wrapped in a try/catch block. Thrown errors (expected or not) can be caught and handled locally throughout the application, but any/all errors that are uncaught or otherwise not dealt with will be caught by the top level catch. Here the loading state is removed (in case the error occured during an active loading state) and an error message is displayed to the user.
