# Create a List of Custom Components
[components_image]: https://github.com/ETOILES-Lab/F-Prime-FSW-Tutorials/blob/main/wiki-images/updated%20powersat%20diagram.png
[fsw_definitions]: https://github.com/ETOILES-Lab/F-Prime-FSW-Tutorials/blob/main/wiki-references/PowerSat_FSW_Definitions_CheatSheet.pdf
[component_definitions]: https://github.com/ETOILES-Lab/F-Prime-FSW-Tutorials/blob/main/wiki-references/PowerSat_Component_Definition_Table.pdf
[custom_component_definitions]: https://github.com/ETOILES-Lab/F-Prime-FSW-Tutorials/blob/main/wiki-references/PowerSat_Custom_Component_Explanation.pdf

Before deciding what custom components are needed, he mission objectives and requirements must be defined. After understanding the mission architecture and the needed software support, the F Prime components needed to create the FSW can be determined.

For PowerSat, we spent one quarter defining and iterating the FSW subsystem requirements. Then we began to understand the JPL provided component functionality as described in the [previous wiki page](https://github.com/ETOILES-Lab/F-Prime-FSW-Tutorials/wiki/JPL-Provided-Components). We decided the necessary provided components and created new components to fulfill any missing pieces in functionality as defined by the requirements. For context on the PowerSat mission and a cheat sheet for some F Prime constructs check out this [document](fsw_definition).

We created an image similar to the [Mars Helicopter example](https://github.com/ETOILES-Lab/F-Prime-FSW-Tutorials/wiki/Intro-to-Developing-F'-Architecture#available-resources). 

<p align="center">
<img align="center" src="https://github.com/ETOILES-Lab/F-Prime-FSW-Tutorials/blob/main/wiki-images/updated%20powersat%20diagram.png" alt="PowerSat F Prime Components" width="400">
</p>

The image is the current iteration of design after several design reviews including a couple with NASA JPL F Prime team members. Accompanying the visual is a [component definition table](component_definition) that described the use of each component in the context of the PowerSat mission. Additionally, the custom components were further defined to indicate port connections and additional details to the internals of each box in [this document](custom_component_definitons). Finally, we used the custom component definitions and the [fprime-visual](https://github.com/fprime-community/fprime-visual) tool to generate a topology which will be described in the [next wiki page](https://github.com/ETOILES-Lab/F-Prime-FSW-Tutorials/wiki/Visualize-Components-using-a-Topology).
