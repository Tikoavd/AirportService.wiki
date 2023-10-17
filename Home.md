# Welcome to the AirportService documentation!

## Architecture
The Airport Service application architecture contains 3 main packages to divide classes or entities by their purpose.
Here they are:
* Entities
* Utils
* Service

Entities used for airport service entities, such as airport, airplane and flight.
Utils used for utility classes or interfaces such as location or time.
Service package contains AirportService singleton class, that control whole airport system, airports and airplanes.

Airport and Airplane classes is just entities, Flight class extends Thread, and each Flight will be run in new thread, for synchronized working and not interrupting each other. 

## Run
Launching the application, it will generate random Airports, place random airplanes there, and schedule randomly generated flights.

To launch the application, we must clone source code from github repository and run it using Intellij IDEA or another IDE, build will be handled by Gradle plugin. Recomended to use Intellij IDEA, because it was not tested to run in another IDE.

![image](https://github.com/Tikoavd/AirportService/assets/114668015/52508827-0d8a-4116-9008-027efba2eef9)

