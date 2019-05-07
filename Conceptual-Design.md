# BLACK BOX
![Cargo Carrying Robot](https://user-images.githubusercontent.com/46650369/52988476-6c7bd580-3425-11e9-90f3-d2daa9c7c733.jpg)

## LIST OF MAIN FUNCTIONS
1. Rope walking capabilities
2. Cargo transportation
3. Stopping mechanism
4. Warning alerts

## User Interaction system behaviour table
|User actions|System behaviour|
|------------|----------------|
|Supply the power input|System initializes|
|****|Asks user for the cargo|
|User places the cargo|System detects the cargo|
|****|System picks up the cargo|
|****|System notifies the user regarding the locking of the cargo|
|****|Asks the user for the distance to be covered|
|User inputs the distance|System accepts the input|
|****|Covers the desired distance|
|****|Sends the notification|
|****|Unloads the cargo|
|****|Sends the notification|
|User shuts the system down|****|

## Functional Tree
![func-tree](https://user-images.githubusercontent.com/46650369/52986960-6256d880-341f-11e9-8938-e2f21b3b91cc.jpeg)

# GLASS BOX
![glass box](https://user-images.githubusercontent.com/47118028/52950627-bf15ad00-33a5-11e9-8ad9-adb1345dfe80.png)


## Morphological Chart
|SI. no|Functions|Mean 1|Mean 2|Mean 3|Mean 4|
|------|---------|------|------|------|------|
|1.|Energy Source|Batteries|Adapters|Solar Panels|Solar panels with battery|
|2.|Sensors|Ultrasonic sensor|IR sensor|Sound sensor|PIR|
|3.|Connectivity|Bluetooth|WLAN|RF module| |
|4.|Loading/Unloading|Robotic gripper|Hook|Horizontal plates|
|5.|Control|Laptop|Mobile|Tablet|External Remote|
|6.|Warning alert|LEDs|Beep sound|LCD|Vibration|

# Conceptual Designs:

# Design Idea 1.

[
![img_20190219_003210](https://user-images.githubusercontent.com/47118028/52972525-30bf1c80-33e1-11e9-8a85-c0e5601230c3.jpg)
](url)



### 1) Uses a hook in order to load and unload the cargo

### 2)The cargo box is mounted with an Screw hook and the robot picks it up using another

### 3)Uses Geared Wheels and DC motors

### 4)A flexible link is mounted on the clamp for picking


# Design Idea 2:

[
![image](https://user-images.githubusercontent.com/47118028/57323470-7a3b2000-7123-11e9-95bb-bf36d77b229e.png)
](url)

### 1)Uses Four bar mechanism For locomotion
### 2)A Gripper is attached at the bottom to pick and release the cargo.
### 3)This system is controlled by Bluetooth module.
### 4)Cargo is to be manually placed on the platform and is picked by the bot.

# Design Idea 3:

[
![image](https://user-images.githubusercontent.com/47118028/57323913-54624b00-7124-11e9-8f99-e1f8ec2d1cce.png)
](url)

### 1)Uses grippers for picking and unpicking the cargo.
### 2)Drones use propellers for locomotion.

# Design Idea 4:

[
![image](https://user-images.githubusercontent.com/47118028/57324056-b4f18800-7124-11e9-90e6-bba8baa19849.png)
](url)

### 1)uses piston to move forward
### 2)compartment stores the cargo using servo motors 
