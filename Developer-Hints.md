# Development Process
## Github
Currently, we are working on two major branches for the [backend](https://github.com/ExplorViz/explorviz-backend) and [frontend](https://github.com/ExplorViz/explorviz-frontend) repository.

- `master`: contains the latest stable, but proably not released yet version (Release Candidate)
- `dev-1`: contains the latest development version

Additionally, we work with feature-based, issue-related, or individual developer-branches, which are merged into the `dev-1` branch via a reviewed pull request.

## Icons
For icons in menus we employ [Octicons](https://octicons.github.com).

# Ember.js and Node.js
## Introduction
During development, you will probably encounter different issues with Ember.js or Node.js. These will ultimately suspend your development.

Therefore, this wiki entry is supposed to gather common problems and workarounds. We encourage you to add unknown problems to the list.

### Do not use Ember's function prototype extensions
https://github.com/ember-cli/eslint-plugin-ember/blob/master/docs/rules/no-function-prototype-extensions.md

### Escaping html in string
Using triple-staches `{{{string}}}` in templates escapes html and allows to use emphasis in text when rendered .

### File watch limit is exhausted
If you encounter an error such as 
```
Build Error (WatchedDir)
watch /home/akr/git/explorviz/explorviz-frontend/public ENOSPC 
```
or something similar, try to increase the monitoring limit for all files inside a directory with
```
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```
More details can be seen [here](https://github.com/guard/listen/wiki/Increasing-the-amount-of-inotify-watchers#the-technical-details).


# Git
## Create a branch in Git from another branch and merge back

1. Create "newBranch" branch off "sourceBranch"
* `$ git checkout -b newBranch sourceBranch`

2. Make changes in your branch "newBranch"
3. Commit changes to branch "newBranch"
* `$ git commit -am "Your message"`

4. Merge your changes in "newBranch" to "sourceBranch" without a fast-forward
* `$ git checkout sourceBranch`
* `$ git merge --no-ff newBranch `

5. Push changes to the server
* `$ git push origin sourceBranch`
* `$ git push origin newBranch`

## Remove cached remote branches which were deleted on origin
`git fetch --prune`

# Docker
## Remove all containers, images, and volumes

```
#!/bin/bash
# Show all (exited / running) ExplorViz containers
docker ps -a -f name=explorviz*

# Delete all (ATTENTION) containers
docker rm $(docker ps -a -q)

# Delete all ExplorViz images
docker rmi -f $(docker images "explorviz/*" -q)

# Delete all (ATTENTION) images
docker rmi $(docker images -q)

# Delete all (ATTENTION) volumes
docker volume prune -f
```

# MongoDB Compass
1. Download and install the MongoDB GUI Interface for [macOS](https://downloads.mongodb.com/compass/mongodb-compass-1.19.0-darwin-x64.dmg), [Windows](https://downloads.mongodb.com/compass/mongodb-compass-1.19.0-win32-x64.msi), or [Linux](https://downloads.mongodb.com/compass/mongodb-compass_1.19.0_amd64.deb)
2. Start the tool
3. Change host settings if necessary, e.g., port `27018` for landscape DB
4. Hit `Connect` and inspect the MongoDB instance and its saved documents

# TypeScript
A good `Getting Started` can be found [here](https://www.logicbig.com/tutorials/misc/typescript/getting-started.html).

## Native Classes
When creating a new Ember class, it looks like the following (in this case a service)

```
export default Service.extend({

});
```

In comparison, native classes look a little different.

```
export default class ExampleClass extends Service {

}
```

They have an actual name, which is also used as a type by TypeScript.

If one wants to extend a class with a mixin, one still needs to use the provided extend function.

```
export default class ExampleClass extends Service.extend(mixin) {

}
```

However, native classes and Ember's classic classes mainly differ in the syntax inside their class body.

Some more detailed information on native classes can be found [here](https://www.pzuraq.com/coming-soon-in-ember-octane-part-1-native-classes/).

## Class Properties

Ember classes are defined using object notation (key-value pairs), so properties are separated by commas and the property name and value divided by a colon.

```
export default Service.extend({

  products:  ['Apple', 'Banana', 'Cherry'],
  productCount:  [122, 200, 640]

})
```

Native classes use a to most developers more familiar, Java-like syntax, i.e., assigning a value using equal-sign notation and ending a statement with a semi-colon. 

```
export default class ExampleClass extends Service {

  products =  ['Apple', 'Banana', 'Cherry'];
  productCount =  [122, 200, 640];

}
```



## Functions

Functions are the same in both notations except for the trailing comma at the end.

```
export default class ExampleClass extends Service {

  products =  ['Apple', 'Banana', 'Cherry'];
  productCount =  [122, 200, 640];

  resetStorage() {
    for(let i = 0; i < this.get('productCount').length; i++) {
      this.get('productCount')[i] = 0;
    }
  }
}
```



## Computed Properties

Instead of using functions, Ember provides a feature called computed properties. Instead of having to make a function call, we can access the return value as if it were a property instead. The classic

```
fullName: computed('firstName', 'lastName', function() {
  return `${get(this, 'firstName')} ${get(this, 'lastName')}`;
}),
```

in native becomes

```
@computed('firstName', 'lastName')
get fullName() {
  return `${get(this, 'firstName')} ${get(this, 'lastName')}`;
}
```

The **@computed** decorator notation is just another syntax one needs to get used to, but semantically both are the same and will also be used when injecting a service in another component or service.

## Inject Services

In classic syntax, services are injected in one of the following ways

```
session: service(),
```

```
session: service('session'),
```

We can either provide the service's name as an argument or not. Passing it as an argument is usually not necessary, but in cases where the service is placed in a sub-directory of the services folder, it is a must.

In native syntax, we again use a decorator

```
@service session;
```

```
@service('session') session;
```

The reason for showing both options is that when using TypeScript, the name should always be provided, since only then TypeScript will know the type of the service. But more on that in the corresponding chapter.

## Actions

We can use actions inside templates to call functions defined in the corresponding component. In classic syntax, these functions are defined in a property called 'actions' like this

```
actions: {
  onCheckboxPressed() {
    this.toggleProperty('checkboxValue');
  }
}
```

While it is possible to do it almost identically in native syntax,

```
actions = {
  onCheckboxPressed() {
    this.toggleProperty('checkboxValue');
  }
}
```

there is a more elegant way using decorators. One does not have to define every action inside a single property, but can just declare a method as usual and annotate it to make it an action.

```
@action
onCheckboxPressed() {
  this.toggleProperty('checkboxValue');
}
```

*WIP*

# TypeScript

*WIP*