![](https://github.com/ExplorViz/Docs/blob/master/images/explorviz-logo.png)

Welcome to the [ExplorViz](https://www.explorviz.net) documentation (Docs) wiki!

The following sections describe the project and how to create the necessary preconditions for [ExplorViz](https://www.explorviz.net), as well as how to install and configure it. The first section describes the general procedure for users on how [ExplorViz](https://www.explorviz.net) can be used. The second section offers more detailed information how to get started with [ExplorViz](https://www.explorviz.net) as a developer.

# Project Description
ExplorViz uses dynamic analysis techniques to provide live trace visualization of the communication in large software landscape. It targets system and program comprehension in those landscapes while still providing details on the communication within an application. A landscape perspective enriches current system visualizations with additional abstraction levels for efficient comprehension of communication between hundreds of applications which is often encountered in, for instance, Cloud environments. On the application level perspective, ExplorViz utilizes the 3D city metaphor combined with an interactive concept of showing only details that are in focus of the analysis. For best accessibility, ExplorViz is a web-based tool featuring cutting-edge technologies like WebGL and HTML 5.

Given the 3D city metaphor visualization of an application, we investigate new interaction styles and higher immersion for a more effective and efficient program comprehension process. For this purpose, we utilize uprising technologies and evaluate developed approaches in experiments with real test subjects.

The usability and effectiveness of ExplorViz has been investigated in controlled experiments which resulted in increased efficiency and effectiveness over competing approaches.

# Quick Start Guide for users 
## Version 1.2.0 and later (latest version)
1. Install the latest [Chrome](https://www.google.de/chrome/index.html) or [Firefox](https://www.mozilla.org/de/firefox/new/) browser.
2. Start a server on which ExplorViz should run (a fully-configured docker container can be found [here](https://github.com/ExplorViz/explorviz-docker)).
3. Start monitoring an (Java) application 
   1. A sample application can be found [here](https://github.com/czirkelbach/kiekerSampleApplication).
   2. To instrument your own application, the fundamental monitoring set up can be found [here](https://github.com/ExplorViz/explorviz-monitoring).

## Version 1.1.1 and earlier
1. Download the [latest release](https://github.com/ExplorViz/ExplorViz/releases/latest).
2. Put the `ROOT.war` into your application server (e.g., [Apache Tomcat](http://tomcat.apache.org)).
3. Add the `explorviz-monitoring.jar` to your application's `lib` folder.
4. Locally start your application with the additional parameter `-javaagent:lib/explorviz-monitoring.jar`.
5. Open `http://127.0.0.1:8080` in your HTML5 compatible browser (e.g., Chrome). As default, ExplorViz monitors all method calls. You might want to configure the monitoring beforehand.

# Quick Start Guide for developers 
## Version 1.2.0 and later (latest version)
1. Install the latest [Chrome](https://www.google.de/chrome/index.html) or [Firefox](https://www.mozilla.org/de/firefox/new/) browser.
2. Install and configure the [backend](https://github.com/ExplorViz/explorviz-backend) and [frontend](https://github.com/ExplorViz/explorviz-frontend).
3. Take a look at [Developing Extensions](https://github.com/ExplorViz/Docs/wiki/Developing-Extensions).

## Version 1.1.1 and earlier
1. Install the latest [Chrome](https://www.google.de/chrome/index.html) browser.
2. Download the [Eclipse IDE for Java and DSL Developers](http://www.eclipse.org/downloads/) and JDK 8.
3. Extract and start the IDE.
4. Install the latest [Google Webkit Toolkit Eclipse Plugin](https://developers.google.com/eclipse/docs/download).
5. Download the four projects [Common](https://build.se.informatik.uni-kiel.de/ExplorViz/explorviz-github-archive/common), [Analysis](https://build.se.informatik.uni-kiel.de/ExplorViz/explorviz-github-archive/analysis), [Monitoring](https://build.se.informatik.uni-kiel.de/ExplorViz/explorviz-github-archive/monitoring), and [ExplorViz (Server)](https://github.com/ExplorViz/ExplorViz).
6. Import the four projects into the previously downloaded Eclipse IDE.
7. Start the Server component by clicking `ExplorViz Server` in the run menu.
8. Start your Chrome Browser and navigate to `http://localhost:8888`.
9. After each change to the source code, you can press `F5` to see the conducted changes.
10. To get input, you can use the `Start Monitoring Test App` from the run menu or proceed like described in the *Quick Start Guide* above. 

