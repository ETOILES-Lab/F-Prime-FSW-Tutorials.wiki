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

The image is the current iteration of design after several design reviews including a couple with NASA JPL F Prime team members. Accompanying the visual is a [component definition table](component_definition) that described the use of each component in the context of the PowerSat mission. The bold components in the document are provided by JPL, all others are custom components. The same table is listed at the end of this page in Markdown.

Additionally, the custom components were further defined to indicate port connections and additional details to the internals of each box in [this document](custom_component_definitons). Finally, we used the custom component definitions and the [fprime-visual](https://github.com/fprime-community/fprime-visual) tool to generate a topology which will be described in the [next wiki page](https://github.com/ETOILES-Lab/F-Prime-FSW-Tutorials/wiki/Visualize-Components-using-a-Topology). Note that the documents linked regarding FSW architecture are still in development and will be updated.

| Component Name                 | Component Use/Functionality |
| ------------------------------ |-|
| Core SW                        |
| Health                         | Software watchdog to check for process stall and trigger a soft reset |
| Telemetry Database             | Location where all telemetry from all applications is stored with unique IDs |
| Fatal Handler                  | Fatal events are reported to Fatal Handler |
| Parameter Database             | Location where all parameters used are stored and can be modified via commands from ground |
| Buffer Manager                 | Component to protect memory allocations using Linux provided system calls |
| Rate Group Driver              | Runs all active rate groups. Activates a rate group based on time passed. |
| Active Rate Group              | A rate group to activate a component when an event must occur. Used in various applications and managers |
| Event Logger                   | Collects all the events and sends to ground and the Com Logger |
| Com Logger                     | Logs all events and telemetry in a file |
| Time                           | Uses linux gettimeofday(), may be replaced with custom component to get time using GPS |
| Clock Synch                    | Synchronize computer clock using a TBD method (GPS or ground) |
| Memory Scrubber                | Performs checksum on extra flight image copies, overwrites erroneous images if needed |
| Thermal                        | Collects thermal data from all spacecraft bus temperature sensors and thermocouples |
| Power                          | Collects power data from all spacecraft bus power sensors, collects battery status information |
| Battery Driver                 | Gets status and fault information from battery management system microcontroller. Connected to the Power component. |
| Sensor Drivers                 | Collects TBD data from a TBD type of sensor. Used in various components. |
| ADCS SW                        |
| Active Rate Group              | A rate group to activate a component when an event must occur. Used in various applications and managers |
| Gyroscope                      | Collects data from all gyroscopes. Reports status. |
| Accelerometer                  | Collects data from all accelerometers. Reports status. |
| Magnetometer                   | Collects data from all accelerometers. Reports status. |
| GPS                            | Collects data from the GPS and reports as needed. |
| Comms SW                       |
| Active Rate Group              | A rate group to activate a component when an event must occur. Used in various applications and managers |
| File Uplink                    | Receives files and stores in memory |
| File Downlink                  | Manages file downlink queue using commands and sends files to ground |
| Command Sequencer              | Executes commands at the correct time based on a binary file |
| Command Dispatcher             | Decodes an incoming packet and sends to the correct component based on the opcode. |
| File Manager                   | Creates interface for operators to access file system |
| Packet Framer                  | Converts data to a CCSDS-like packet to be sent over radio |
| Packet Deframer                | Converts CCSDS-like from radio to a data packet |
| UHF Radio                      | Uses radio chip’s SPI interface to send/receive framed packets |
| Beacon                         | Gets data from telemetry database and constructs the predefined beacon. Sends to UHF radio. |
| Payload SW                     |
| High Power Board Controller    | Collects data from various sensors on the high powered board. Operates the LED for power dissipation. Reports status packet. |
| Solar Array Payload Controller | Collects data from various sensors. Reports status packet. |
| Camera                         | Takes a picture in TBD format using a camera. Compresses images. |

