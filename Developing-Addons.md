In order to create an addon run `ember addon <addon-name>`. Place your content (routes, templates, components,..) in the subdirectory **addon/**. This is the addon's namespace. Everything you will generate in **addon/** will be exported in **app/** automatically and thus is merged with the application's namespace. Normally you do not have to change anything in **app/**.

## Developing Rules
Pass _AuthenticatedRouteMixin_ to every route you add. This way users have to login in order to access your route. It should look like this: 
```javascript
//your-addon-name/addon/routes/
import Ember from 'ember';
import AuthenticatedRouteMixin from 'ember-simple-auth/mixins/authenticated-route-mixin';

export default Ember.Route.extend(AuthenticatedRouteMixin, {
      //Place your code here.
});
```
In the next step you will make your addon's routes accessible to the application.
Add the addon routes to the application's router.js and add labels for the buttons in the navigation menu. Create an instance-initializer with `ember g instance-initializer <addon-name>`. It should look like this:

```javascript
//your-addon-name/addon/instance-initializers/
import Ember from 'ember';

export function initialize(applicationInstance) {

let router = applicationInstance.__container__.lookupFactory('router:main');
let app = applicationInstance.lookup('route:application');
navbarService: Ember.inject.service('navbar-labels'),

//Add label for a button in the application's navigation menu.
app.get('navbarService').navbarLabels.addObject('<route-name>');

//Add route in application's router.js.
  router.map(function(){
	this.route('<route-name>');
});

}

export default {
  name: '<instance-initializer-name>',
  initialize
};
```
If you want to test your addon against the application without installing it all the time, use `npm link` to link your addon to the application locally.

## Install Addon
Run `ember install <git-URL>`. Changes in your addon require new installation.

## Remove Addon
Remove the addon from application's package.json. Then run `npm prune`.