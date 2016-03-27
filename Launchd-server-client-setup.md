If you want to have a single process running that stores the credentials and does the heavy-lifting for JIRA access, you can set up a launchd controlled process that acts as the server. Client scripts then can be trivial, and there is a preconfigured "browser-glue.rb" that can act as the client and be attached to a keyboard shortcut via Automator.

### Install server as a launchd process

1. Copy sample plist file into LaunchAgents directory

 * Be sure to edit the file contents to the correct path to rbenv and the script

  ```
  cp sample-local.jira-glue.plist ~/Library/LaunchAgents/local.jira-glue.plist
  ```

2. Register the daemon (this should start it immediately, and on every computer restart)

  ```
  launchctl load ~/Library/LaunchAgents/local.jira-glue.plist 
  ```

##### Test out server and browser-glue client
 * Navigate in Chrome to a JIRA issue, filter, or search
 * In terminal from the main directory of the repo:

    ```
    ruby browser-glue.rb
    ```

* Success is having the client print out a response, and the JIRA key and description will be on your clipboard
* Failure modes: 
  * If credentials are wrong, you will see a notification
  * If browser tab does not contain a JIRA issue or filter, you will see a notification
  * If jira-glue server is not running correctly, you will not get a response from the ruby client script

##### Debug

* Tail the error and standard output from the launchd process to confirm it's running and with no errors:

```
tail -F /tmp/jira-glue.*
```

* If it's not running, make sure the launchd steps were followed correctly. Also check the "Console" app for errors regarding `jira-glue`