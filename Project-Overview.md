Project Long Title: Activity Classification with the Thingy:52  
Project Short Title: Jupiter-Black

---

## Scenario / Description
Uses the Thingy:52 to detect a person's physical activity.  
Activities detected include sitting, standing, walking and running.  
Once an activity is detected, it will be displayed on the PC Website.

## System Overview 
### Diagram
![Project_System](https://github.com/nawal-0/Jupiter-Black/assets/140460160/59088a55-87f0-413c-9595-eefe193fa279)

### Flowcharts
![Project_Flowcharts](https://github.com/nawal-0/Jupiter-Black/assets/140460160/9e9c69c6-1b17-45dc-8e31-be4f03a8ef96)


## Key Performance Indicators
### 1. Sensor Data
Able to get accurate information from the motion sensor and the accelerometer on the Thingy:52

### 2. Send Data between Board and PC GUI
Board will use JSON messages to communicate with GUI and vice versa. After activity has been classified board should send the data in JSON format to the GUI.  
The format will be {data: 0001} where:
* 0000 - sit 
* 0001 - stand
* 0010 - walk
* 0011 - run

### 3. Able to Classify Multiple Activities
Using the ML Detection Model, the system should be able to accurately classify physical activities. Example: if a person is walking, it should be able to detect that the activity is walking. And, it should be able to classify other physical activities as well such as walking, standing, sitting or running.

### 4. PC Website
Having a simple UI to showcase what the current physical activity of the person is. If the person is walking, it should show an icon of a person walking. It should update and refresh at regular intervals so that when the person changes the activity they are doing, it will update to reflect the change.

### 5. PC Website - Smart Badges
Able to send commands to/control the sensor using the PC Website. Website will have buttons, example 'sleep', pressing this should cause it to go to sleep.

## Sensor Integration
Sensors used: Accelerometer and Motion Sensor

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

