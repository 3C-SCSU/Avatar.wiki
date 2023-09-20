
# Donation Procedure
Donations require at least two users. 
1. Operator - Operates OpenBCI software, adjusts headset, coordinates starting and stopping a recording, stores data
2. Volunteer - Wears the headset and follows the visualization procedure to generate data  

## Current Procedure
Current donations should use procedure v1.02. Follow the operations procedure and have the volunteer record data using only visualization following Visualization Procedure v1.02 

### Operations Procedure - v1.02
 1. Place Volunteer on a chair in front of the central table in the BCI lab, facing away from the table. 
 2. Complete [*Headset Preparations*](#headset-preparations) outlined below
 3. Have Volunteer visualize the drone actions from the perspective of the drone in the center of the table
 4. Operator tells Volunteer to clear head for a 5 second duration 
 5. Operator tells Volunteer when to start visualization procedure
 6. Operator records data stream for 10 seconds
 7. Operator stops data stream and tells Volunteer to stop visualizing
 8. Repeat Step 1 and Step 2 trying to generate at least ten files of data per drone action. 
 9. Operator saves the files in a directory with a name corresponding to the label associated with the drone action
 
 ### Visualization Procedure - v1.02
 As referenced in the operations procedure, visualize all actions from the perspective of the drone, similar to the view one would see from the drone's camera feed or using the Virtual Reality mode with the VR goggles. Visualize the action completing and repeat the visualization throughout the duration of the 10 second data stream recording until told to stop by the Operator. 
  
 
 - **backward** - Drone hovering above the table moves backward in a straight line away from the front of the table. 
 - **down** - Drone hovering near the ceiling moves straight vertically downward to a height halfway between the table and ceiling.
 - **forward** - Drone hovering above the table moves forward in a straight line toward the front edge of the table. 
 - **land** - Drone hovering above the table moves lands on the tables surface. 
 - **left** - Drone hovering  halfway above the table moves in a straight line horizontally to its left.
 - **right** - Drone hovering  halfway above the table moves in a straight line horizontally to its left.
 - **takeoff** - Drone takes off from the table's surface.
 - **turn_left** - Drone hovering above the table rotates 45 degrees counter clockwise.
 - **turn_right** - Drone hovering above the table rotates 45 degrees clockwise.
 - **up** - Drone hovering halfway above the table and ceiling moves straight vertically upward to a height near the ceiling.

 

## Headset Preparations
 1. Insert Dongle into USB port and launch the OpenBCI GUI software
 2. Start OpenBCI session
 3. Select LIVE (from Cyton) and 16 channels 
 4. Place headset on volunteer, make adjustments, and attach ear clips
 5. Using the drop down menu, select the *Impedence Test* widget and complete the test
 6. Attempt to have all 16 channels display *Not Railed*
 
### Notes: 

 - Check if the volunteer has a history of migraines. If so, consider having the volunteer not donate or be prepared to request  ending the session early if needed.
 - It may be difficult to get a good reading or placement of the headset on volunteers with thick hair or large heads
 - It may be easier and more comfortable to loosen the spikey and flat units before placing the headset on the volunteer
 - Be careful when loosening or tightening the spikey units so that the wires are not twisted or disconnected 
 - When setting the file location for brain streamer, the data may still be saved to default location of /home/[user]/Documents/OpenBCI_GUI instead the file location you chose. Check there if you didn't see data files in your chosen location

[OpenBCI documentation](https://docs.openbci.com/Software/OpenBCISoftware/GUIDocs/)

Procedure Log: *TODO: insert link to procedure log*

# Additional Information 
##  IRB
In order to maintain compliance, all volunteers must complete a [consent form](https://github.com/3C-SCSU/Avatar/blob/brainwave-donation-form/informed-consent.docx). 


## Standardized Donations

In order to generate a more accurate model, it is best if all brainwave data is generated following a similar pattern. As more data is collected, the model can be retrained and upgraded using additional data and alternative donation procedures. 

###  Labeling 
For model training, it is important that the correct label can be attached to the brainwave data. Currently, we are storing data in directories with names corresponding to the action the volunteer was thinking about when generating the brainwave data. 

### Current Labels
These are the labels associated with model v3. Update this field as new models are generated with additional action possibilities. 
 - backward
 - down
 - forward
 - land
 - left
 - right
 - takeoff
 - up
 




