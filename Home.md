![](https://github.com/ExplorViz/Docs/blob/master/images/explorviz-logo.png)

Welcome to the [ExplorViz](https://www.explorviz.net) documentation (Docs) wiki!

The following sections describe the project and how to create the necessary preconditions for [ExplorViz](https://www.explorviz.net), as well as how to install and configure it. The first section describes the general procedure for users on how [ExplorViz](https://www.explorviz.net) can be used. The second section offers more detailed information how to get started with [ExplorViz](https://www.explorviz.net) as a developer.

# Project Description

ExplorViz uses dynamic analysis techniques to provide live trace visualization of the communication in large software landscape. It targets system and program comprehension in those landscapes while still providing details on the communication within an application. A landscape perspective enriches current system visualizations with additional abstraction levels for efficient comprehension of communication between hundreds of applications which is often encountered in, for instance, Cloud environments. On the application level perspective, ExplorViz utilizes the 3D city metaphor combined with an interactive concept of showing only details that are in focus of the analysis. For best accessibility, ExplorViz is a web-based tool featuring cutting-edge technologies like WebGL and HTML 5.

Given the 3D city metaphor visualization of an application, we investigate new interaction styles and higher immersion for a more effective and efficient program comprehension process. For this purpose, we utilize uprising technologies like the Microsoft Kinect v2 and the Oculus Rift. Furthermore, we explore possibilities to physically touch and interact with the 3D software models by utilizing 3D printing. We evaluate those approaches in controlled experiments with real test subjects.

The usability and effectiveness of ExplorViz has been investigated in controlled experiments which resulted in increased efficiency and effectiveness over competing approaches.

This project is a WIP replica of ExplorViz's visualization component. It substitutes GWT client-code with EmberJS. This is only the frontend, you will need the backend as well for production. However, you can mock the backend as shown in the development section below.

# Start guide for users:

1. Install the latest [Chrome Browser](https://www.google.de/chrome/index.html).
2. Start a server on which ExplorViz should run (a fully-configured docker container can be found [here](https://github.com/ExplorViz/explorviz-docker)).
3. Start monitoring an (Java) application 
   1. A sample application can be found [here](https://github.com/czirkelbach/kiekerSampleApplication).
   2. To instrument your own application, the fundamental monitoring set up can be found [here](https://github.com/ExplorViz/explorviz-monitoring).

# Start guide for developers:

1. Install the latest [Chrome Browser](https://www.google.de/chrome/index.html).
2. Install and configure the [backend](https://github.com/ExplorViz/explorviz-backend) and [frontend](https://github.com/ExplorViz/explorviz-frontend).
3. Take a look at [Developing Extensions](https://github.com/ExplorViz/Docs/wiki/Developing-Extensions).


	