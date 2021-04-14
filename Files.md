You can actually host files on Interclip, here is the documentation for all of that.

## Frontend 
There is a simple interface at `/file` which is powered by a JS script, which upon selection of a file (drag n' drop, input selection, or pasting of an image) does these things:
1. Checks if the file isn't over the `fileSizeLimitInMegabytes` limit
2. Starts a `XMLHttpRequest()` (please don't kill me for not using `fetch()`, but `XMLHttpRequest()` let's me update the progress bar)
3. Updates the progress bar on every `onprogress` event
4. If the upload succeeds, it creates a form (along with an anti-CSRF token and the returned URL) and submits it to `includes/new`, where the user gets a code for their file