To launch the browser-glue (or other) client from a hotkey, you can use the following:

* Use Automator (recommended)
* Alfred with power pack
* QuickSilver
* Etc..

Note: by default the browser-glue requires Google Chrome for the browser integration (see examples for how to specify a different browser in config file, currently Safari is the only other browser supported)

### Using Automator (as of OS X 10.10+)
* Launch "Automator"
* Create new "Service"
* Ensure that service receives 'no input' in 'any appliction'
* For action, select "Run Shell Script"
* Enter command to run script via rbenv, e.g.: `/Users/<username>/.rbenv/shims/ruby /Users/<username>/software/jira-glue/browser-glue.rb`
* Save action with a descriptive name
* Go to "Automator" menu, then "Services" > "Services Preferences"
* Find the new action and click to add a shortcut key (for example, could use CTRL-J for Jira, which doesn't conflict with built-in Chrome or global shortcuts)

###### Using Alfred, Quicksilver, etc
* Follow application-specific instructions to run a custom script based on a keyboard shortcut
* Run the file `browser-glue.rb` ensuring that correct Ruby version and Gems are picked up
  * E.g. `/Users/<username>/.rbenv/shims/ruby /Users/<username>/software/jira-glue/browser-glue.rb`
* Tip: if using Terminal, you may want to go to "Preferences" > Settings > Default profile > Shell and select "Close if the shell exited cleanly" under "When shell exits"