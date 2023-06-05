Table of contents

- [GUI Design](https://git.chalmers.se/courses/dit113/2023/group-13/kiwi/-/wikis/GUI-Design)   
 - [List of requirements](https://git.chalmers.se/courses/dit113/2023/group-13/kiwi/-/wikis/List-of-requirements)
  - [Sprint #0 Delivery](https://git.chalmers.se/courses/dit113/2023/group-13/kiwi/-/wikis/Sprint-%230-Delivery)
  - [Sprint #1 Delivery](https://git.chalmers.se/courses/dit113/2023/group-13/kiwi/-/wikis/Sprint-%231-Delivery)
  - [Sprint #2 Delivery](https://git.chalmers.se/courses/dit113/2023/group-13/kiwi/-/wikis/Sprint-%232-Delivery)
  - [Sprint #3 Delivery](https://git.chalmers.se/courses/dit113/2023/group-13/kiwi/-/wikis/Sprint-%233-Delivery)
  - [Team Agreement](https://git.chalmers.se/courses/dit113/2023/group-13/kiwi/-/wikis/Team-Agreement)

## About the project

The purpose of this project is to monitor an area or a sector of an area. The intended use case of the project is primarily home security, where the sonar system would act as a "tripwire" to detect moving objects that are not permitted to be within a certain area. The project makes use of 3 sensors. Two ultrasonic sensors, one temperature sensor, and one actuator,
the servo motor. These sensors are connected to a Wio terminal, a microcontroller.

The idea is to have two ultrasonic sensors which are rotating on top of a Servo motor. The sensor will send and receive high-frequency sound waves to detect items within a certain radius of the sensor. The ultrasonic sensors work by transmitting and then awaiting an echo. The function of the temperature sensor is to measure the temperature and then calculate the speed of sound which is used when calculating the number of milliseconds to wait for the echo. The servo motor is constantly aware of its current degree and together with the ultrasonic sensor, the microcontroller publishes degree and range data over WiFi to the topic: `KiWaveSonarData`.

The frontend utilises SvelteJS and other JS libraries to subscribe to the topic: `KiWaveSonarData`. When new information is received by the frontend, it is parsed, and displayed on the screen to the end user, in the form of a radar image which includes range and degree of the object relative to the sensors.

**Roles**
- Wio Terminal: Publisher/Subscriber
- GUI (frontend): Subscriber/Publisher

**Team members**

- Kaisa Arumeel
- Milad Tamaddondar
- Omid Khodaparast
- Alexander Säfström
- Amirpooya Asadollahnejad
- János Litkei

**Commit Guidelines**

Commits should be structured in the following format:

-m issue number issue title -m description of how the commit is related to the issue

**Review Guidelines**

When reviewing, make sure to be nice to assignee and if there is a problem with the PR, suggest at least one possible solution. Try to be specific when mentioning a problem in a task. For instance, if it is coding task, specify the exact lines of code that need to be changed. If that is not possible, request a review from another teammate. Moreover, try to write your review in a way that that each problem and its possible solution/suggestion is distinguishable from the others. If failed to make the review, inform the group or assign another reviewer for the task

## Sequence diagram

<img src="https://github.com/jnsltk/kiwave-sonar-system/blob/a921cff26a3625b1a8911e5ecf0ce3f2966f95dc/Resources/Sequence%20diagram/UpdatedSequenceDiagram.png?raw=true" style="width:80%">

## Component diagram

<img src="https://github.com/jnsltk/kiwave-sonar-system/blob/a921cff26a3625b1a8911e5ecf0ce3f2966f95dc/Resources/ComponentDiagram/ComponentDiagram.png?raw=true" style="width:80%">
