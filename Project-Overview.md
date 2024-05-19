Project Long Title: Activity Classification with the Thingy:52  
Project Short Title: Jupiter-Black

---

## Scenario / Description
Uses the Thingy:52 to detect a person's physical activity.  
Activities detected include sitting, standing, walking and running.  
Once an activity is detected, it will be displayed on the PC Website.
Given user's height and weight, calculate how much energy they use.

## System Overview 
### Diagram
![4011-Project_System](https://github.com/nawal-0/Jupiter-Black/assets/140460160/0229f01d-2704-4db6-9d9b-22c8215c8100)

### Flowcharts
![Project_Flowcharts](https://github.com/nawal-0/Jupiter-Black/assets/140460160/9e9c69c6-1b17-45dc-8e31-be4f03a8ef96)


## Key Performance Indicators
### 1. Accuracy of Classification
Using the ML Detection Model, the system should be able to accurately classify physical activities. Example: if a person is walking, it should be able to detect that the activity is walking. And, it should be able to classify other physical activities as well such as walking, standing, sitting or running.  
Misclassification rate should be below 80% on average


### 2. Rate of Fetching Sensor Data
The device must receive sensor data by more than 5Hz


### 3. Accuracy of Accelerometer
Steady state acceleration (gravity) accuracy is 95% or greater


### 4. GUI Refresh Rate
Having a simple UI to showcase what the current physical activity of the person is. If the person is walking, it should show an icon of a person walking. It should update and refresh at regular intervals, at 5Hz or more, so that when the person changes the activity they are doing, it will update to reflect the change.

### 5. Response to User Input/Button Press
Allows user to send commands to/control the sensor using the PC Website. Website will have buttons, example 'start', pressing this should cause the sensor to start. Response to any input should occur within 5 seconds or less

## Sensor Integration
Sensors used: Accelerometer 

![sensor integration](https://github.com/nawal-0/Jupiter-Black/assets/140460160/5afe7ba9-d693-49bb-95bb-832d20982f66)


## DIKW Pyramid Abstraction
* **Data** - Sensor data collected from the Thingy:52 (Accelerometer and Motion Sensor)
* **Information** - Processing the collected data. Using documentation on the sensors to extract features such as steps, acceleration, orientation, etc.
* **Knowledge** - Deriving patterns and Using the trained ML model to classify activities based on the data.
* **Wisdom** - Taking the classified activity information and displaying it on the PC GUI.

## Wireless Network Communications
![wireless network](https://github.com/nawal-0/Jupiter-Black/assets/140460160/ff9d9ac1-714c-4324-b7d2-469713829713)

## Equipment Required
* Thingy:52
* nrf52dk board

## Progress
* (28/4) - Accelerometer is setup. Able to get data from it.
* (29/4) - Started on the PC website. Currently only shows the homepage with project title.
* (5/5) - Machine Learning performance achieved 100% on testing set for both k-NN and logistic regression. Starting to implement on thingy52.
* (7/5) - Bluetooth communication working with nrf52DK. Added activity icons on the website
* (8/5) - Implemented buttons for starting and stopping the device
* (10/5) - Speaker function implemented. UUID filter added to make Bluetooth communication easier.
* (13/5) - Implemented text entry for inputting user's weight
* (14/5) - Finished setting up JSON parsing. Conducted tests to check that data from node displays on the PC website
* (18/5) - Implemented text entry for inputting user's height

