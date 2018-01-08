# Backend
Since ExplorViz's backend is defined as a RESTful Web service utilizing the [Jersey framework](https://jersey.java.net/), data exchange is based on resources (e.g. [LandscapeResource](https://github.com/ExplorViz/explorviz-ui-backend/blob/master/src/main/java/net/explorviz/resources/LandscapeResource.xtend)). Plugins may consist of multiple computations, classes etc., but in the end they transport and receive data via one or more resources.

## Development
Follow the instructions in the provided [Dummy Extension](https://github.com/ExplorViz/explorviz-backend-extension-dummy).

# Frontend
In order to create an addon run `ember addon <addon-name>` or get the [explorviz-frontend-plugin-example](https://github.com/ExplorViz/explorviz-frontend-plugin-example/tree/master). Place your content (routes, templates, components,..) in the subdirectory **addon/**. This is the addon's namespace. Everything you will generate in **addon/** will be exported in **app/** automatically and thus is merged with the application's namespace. Normally you do not have to change anything in **app/**.
For more general information about developing an Ember addon visit [EmberCLI-Extending](https://ember-cli.com/extending/#developing-addons-and-blueprints).

## Developing Rules

### Authentication

Pass _AuthenticatedRouteMixin_ to every route you add. This way users have to login in order to access your route. It should look like this: 
```javascript
//your-addon-name/addon/routes/
import Ember from 'ember';
import AuthenticatedRouteMixin from 'ember-simple-auth/mixins/authenticated-route-mixin';

export default Ember.Route.extend(AuthenticatedRouteMixin, {
      //Place your code here.
});
```

### Connecting to core

In the next step you will make your addon's routes accessible to the application.
Create an instance-initializer with `ember g instance-initializer <addon-name>`.
This instance-initializer will add the addon routes to the applications router and insert labels for the buttons in the navigation menu.
Your addon is then reachable via a single navbar entry. 
It should look like this:

```javascript
//your-addon-name/addon/instance-initializers/
import Router from "explorviz-ui-frontend/router";

export function initialize(appInstance) {

  const service = appInstance.lookup("service:page-setup");

  if(service){
    service.get("navbarRoutes").push("Discovery");
  }

  Router.map(function() {
    this.route("Discovery");
  });
}

export default {
  name: 'explorviz-frontend-extension-discovery',
  initialize
};
```

### How to use CSS

Create a file called `style.css` in your addon's *vendor* folder. Then, open the addon's *index.js* file and apply necessary changes based on the following code segment

```javascript
//your-addon-name/index.js
module.exports = {
  name: 'your-addon-name',

  included: function(app) {
    this._super.included.apply(this, arguments);    
    app.import('vendor/style.css');
  }
};
```

## Working locally
If you want to test your addon against the application without installing it all the time, use `npm link` to link your addon to the application locally. Enter the following commands in your CLI (you might need to use sudo):

1. `npm link` in the addons root folder
2. `npm link <your-addon-name>` in the frontends root folder
3. Add `"<your-addon-name>": "latest"` **at the end** of the _devDependencies_ in the frontends _package.json_
4. `ember s` in the frontend root folder

**Attention:** There might be an error, if the frontend dependencies are updated, while you are working locally with your addon. Be sure to temporally remove `"<your-addon-name>": "latest"` from the frontends `package.json`. Then update your dependencies and readd `"<your-addon-name>": "latest"`.

### Live reload
You can skip the manual restarting of the embedded web server and use an automatic live reload instead. If you work with `npm link` we highly recommend this setting. Add the `isDevelopingAddon` hook to your addons `index.html` as follows

```javascript
/* jshint node: true */
'use strict';

module.exports = {
  name: 'explorviz-frontend-extension-X',

  isDevelopingAddon() {
    return true;
  }
};
```

## Install (remote) Addon
Run `ember install <git-URL>`. Changes in your addon require `ember init`.

## Remove Addon
Remove the addon from application's package.json. Then run `npm prune`.