# Overview
## Architecture and Software Stack
The following figure shows the architecture of ExplorViz containing realized software services with their most important employed framework and libraries.

### Version 1.4.1 and later (latest)
[![](https://github.com/ExplorViz/Docs/blob/master/images/concepts/software-stack.png)](https://github.com/ExplorViz/Docs/blob/master/images/concepts/software-stack.pdf)

### Version 1.4.0
[![](https://github.com/ExplorViz/Docs/blob/master/images/concepts/software-stack-1.4.0.png)](https://github.com/ExplorViz/Docs/blob/master/images/concepts/software-stack-1.4.0.pdf)

### Version 1.3.0
[![](https://github.com/ExplorViz/Docs/blob/master/images/concepts/software-stack-1.3.0.png)](https://github.com/ExplorViz/Docs/blob/master/images/concepts/software-stack-1.3.0.pdf)

### Version 1.2.0
[![](https://github.com/ExplorViz/Docs/blob/master/images/concepts/software-stack-1.2.0.png)](https://github.com/ExplorViz/Docs/blob/master/images/concepts/software-stack-1.2.0.pdf)

### Version 1.1.1 and earlier
[![](https://github.com/ExplorViz/Docs/blob/master/images/concepts/software-stack-1.1.1.png)](https://github.com/ExplorViz/Docs/blob/master/images/concepts/software-stack-1.1.1.pdf)

# Time-related Data and Time Units
All time-related communication data (e.g., Traces and communication between classes) is stored and processed as `nanoseconds` (devlivered by the monitoring framework [Kieker](http://kieker-monitoring.net)) in ExplorViz. Thus, the default time unit is `nanoseconds` Other representations need to format this data.

The timestamps of landscapes are an exception as they are stored as `milliseconds`.

# Backend
## Landscape Service Data Model
This UML classdiagram illustrates the employed data model for handling and storing reconstructed software landscapes.
All classes extend the basic class "BaseEntity" (since version 1.2.0) 

Please note: Communication (Application- or ClazzCommunication) is always outgoing within our data model.

### Version 1.4.0 and later
[![](https://github.com/ExplorViz/Docs/blob/master/images/concepts/Data_Model_Backend_Landscape_1.4.0.svg)](https://github.com/ExplorViz/Docs/blob/master/images/concepts/Data_Model_Backend_Landscape_1.4.0.pdf)

### Version 1.3.0 and earlier 
[![](https://github.com/ExplorViz/Docs/blob/master/images/concepts/Data_Model_Backend_1.3.0.svg)](https://github.com/ExplorViz/Docs/blob/master/images/concepts/Data_Model_Backend_1.3.0.pdf)

### Version 1.1.1 and earlier 
[![](https://github.com/ExplorViz/Docs/blob/master/images/concepts/Data-Model-1.1.1.svg)](https://github.com/ExplorViz/Docs/blob/master/images/concepts/Data-Model-1.1.1.pdf)

## User Service Data Model
### Version 1.4.0
This UML classdiagram illustrates the employed data model for handling and storing users.

[![](https://github.com/ExplorViz/Docs/blob/master/images/concepts/Data_Model_Backend_User_1.3.1.svg)](https://github.com/ExplorViz/Docs/blob/master/images/concepts/Data_Model_Backend_User_1.3.1.pdf)

## Discovery Service Data Model
### Version 1.4.0
This UML classdiagram illustrates the employed data model for handling the discovery process.

[![](https://github.com/ExplorViz/Docs/blob/master/images/concepts/Data_Model_Backend_Discovery_1.3.1.svg)](https://github.com/ExplorViz/Docs/blob/master/images/concepts/Data_Model_Backend_Discovery_1.3.1.pdf)

# Frontend
## Rendering loop
This diagramm illustrates the rendering loop of ExplorViz's frontend rendering components.

[![](https://github.com/ExplorViz/Docs/blob/master/images/concepts/rendering-loop.svg)](https://github.com/ExplorViz/Docs/blob/master/images/concepts/rendering-loop.pdf)