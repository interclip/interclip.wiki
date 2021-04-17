# The admin bar
When logged in (this can be achieved by visiting `/login`), you can toggle the admin bar.

**Note: you have to have permission to access the admin bar, this can be easily configured by setting the `AUTH_TYPE` to mock in the `.env` file**

## Keyboard shortcuts
You can toggle the admin bar using <kbd>Shift+B</kbd>
## How it looks
![image](https://user-images.githubusercontent.com/29888641/114776334-a67d6380-9d72-11eb-8c84-281f6079bbb1.png)

### Legend
- **Client**: The total time it took the client to render the DOM and fetch all the necessary resources
- **Server**: The total time it took the server to process the request
- **Clips**: The total amount of clips made on the current Interclip instance
- **Files**: The total amount of files and their total size on the `interclip.app` instance
- **Tag@Commit**: Pretty self-explanatory, it displays the latest tag and the newest local commit
- **Memory**: The allocated memory to the PHP script
- **Server load**: Returns three samples representing the average system load (the number of processes in the system run queue) over the last 1, 5, and 15 minutes, respectively ([from the PHP docs](https://www.php.net/manual/en/function.sys-getloadavg.php))
- **PHP: X.X.X**: The local PHP environment version  
- **Uptime**: The total uptime of the server
- **Storage**: The used and total space left on the server