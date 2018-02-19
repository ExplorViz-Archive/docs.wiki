This page presents how one can enable and use debugging modes for the [frontend](https://github.com/ExplorViz/explorviz-frontend) and [backend](https://github.com/ExplorViz/explorviz-backend).

## Backend
### Eclipse Remote Debugging ###
1. Start the GradleTask `appRunDebug` to start the Debugging Server on Port `5005`
2. Setup Debugging: `Run -> Debug Configuration -> Remote Java Application`. Use Port `5005`
3. Run the Debug Configuration

## Frontend
### JS Code Logging
Use debug statements, e.g., `this.debug("my log message", myToBeLoggedObject);` to log any information from your code. You must enable the logging in Google Chrome by passing the logging targets to the debugger. Open the Chrome Dev Tools (Ctrl + Shift + J in Windows) and insert one of the following commands into the console:

1. `debug.enable('route:visualization');` : Google Chrome will only log messages from the visualization route.
2. `debug.enable('route:*, component:landscape-rendering');` : Google Chrome will log messages from any route and the landscape-rendering component.
3. `debug.enable('*');` : Google Chrome will log executed log statement

### JS Code Debugging
1. Open your Google Chrome Dev Tools (Ctrl + Shift + J in Windows)
2. Add the `debugger;` statement to any reachable code segment
3. If the execution reaches the `debugger;` statement, it will pause and highlight the break point in your dev tools. Furthermore you are able to see variables inside of this scope in the *Scope* section.

The screenshot below shows an exemplary execution:

![dev-tools-debugging](https://github.com/ExplorViz/Docs/blob/master/images/dev-tools-debugging.png)

