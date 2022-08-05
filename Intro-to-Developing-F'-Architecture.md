# Introduction to Developing F' Architecture

There are few overall steps to follow when creating a new custom F' Architecture. They are detailed in the [User's Guide](https://nasa.github.io/fprime/UsersGuide/best/development-practice.html). 

This guide only addresses step 1: High Level Design. We will discuss the following topics:
1. Learning about [provided components from JPL](https://github.com/ETOILES-Lab/F-Prime-FSW-Tutorials/wiki/JPL-Provided-Components).
2. Creating a l[ist of the needed custom components](https://github.com/ETOILES-Lab/F-Prime-FSW-Tutorials/wiki/Create-a-List-of-Custom-Components).
3. Creating a topology to [visualize the connections](https://github.com/ETOILES-Lab/F-Prime-FSW-Tutorials/wiki/Visualize-Components-using-a-Topology).

### Background
The Cal Poly ETOILES group is working on a flight mission called PowerSat. PowerSat is a technology demonstration mission of the ability to generate 100W via a deployable solar array on a 3U CubeSat. For this mission, the FSW team had to develop software from scratch. We decided to use NASA JPL's F Prime (F') Framework. There are several initial resources as linked on this Wiki. However, there is a lack of resources about applying the framework to a FSW design. The Cal Poly ETOILES team is now documenting our FSW architecture work and revisions to provide others with resources and lessons.

### Available Resources
Part of the difficulty of creating a flight-ready architecture is a lack of resources about design choices and considerations that need to be made. The only we found for a FSW implementation of F Prime is actually a list of components for the Mars helicopter. The image was found in the [user's guide](https://nasa.github.io/fprime/UsersGuide/user/proj-dep.html).![Mars Helicopter F Prime Components](https://nasa.github.io/fprime/UsersGuide/media/proj_dep1.png)

However, there was no explanation for the component name abbreviations, why to include certain components or what components were mission specific. Following this introduction will be a deep-dive into the process and decisions behind the component and topology for the ETOILES PowerSat mission. We are not suggesting that our design is fully correct and it is still very much a work in progress. We hope to provide an approachable starting point for university small satellite teams or other groups for developing a custom architecture of F Prime components.

### Formal Reports
The ETOILES FSW development was presented at the CubeSat Developer's Conference at Cal Poly San Luis Obispo in April 2022. The poster will be posted here. 

The identified barriers in software development and our resources regarding F Prime will be presented at the International Astronautical Congress Student Competition. The paper will be linked once the conference proceedings have been released.

