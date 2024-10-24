# Avatar GUI3.py Brainwave Reading Tab Implementation (without QtCreator) 
 
* Install Qt to local system   
* Go to terminal and type the command designer  
* QT Designer opens  
* Select the Templates/form you would like to use. I have selected Widget and clicked on create . 
* A new window is created to design. 
* We have different view available, you can slect and unselect them  
* Go to Views -> select / unselect the views you need  
* Available Views in the UI 
* Widget Box 
* Object Inspector  
* Property editor  
* Resource Browser 
* Action Editor 
* Signal/Slot Editor  
* To Create the Brainwave Reading Tab you can select the available widgets available from the Widget Box.  
* I have used various widgets like TabWidget, PushButton, Label, RadioButton, TextEdit from the Widget Box. 
* When you save the file it will be saved with .ui extension. 
* I have used the below widgets to from the widget box  
* For Tabs Brainwave Reading, Transfer Data, Manual Drone Control and Holding Pattern – QTabWidget 
* I have used css for the tab alignment  
* Select a TabWidget from Widget Box and then in Property Editor rename the currentTabText to BrainwaveReading 
* I am using css to add the background color for Brainwave Reading tab 
 
	QWidget{ 
	background:"#4a5b7b" 
	} 
 
* After applying the css 
* Adding css to Qtabwidget to make the left alignment  
 
	QTabWidget::tab-bar { 
	alignment: left; 
	} 
 
* Using Radio Button Widget to add Manual control and Autopilot   
* Logic : The text color of RadioButton is black by default, I am adding css to change the text color to white. 

	QRadioButton{ 
	color:white; 
	} 
 
* After adding css to both the RadioButton 
* Use QPushButton to enter the text Read my mind.. and add a image.  
 
	QPushButton { 
	background-color: rgb(36, 44, 77); /* Default background color */ 
	background-image: url(:/Images/brain.png); 
	color: white; 
	border: none; 
	} 
	QPushButton:hover { 
	background-color: white; /* Change background to white on hover */ 
	color: black; 
	} 

* To add a image right click the widget -> select change stylesheets -> enter the widgetname. In Css select Add Resource background- image  
* Click on Edit 
* Select New Resource File (Create a folder) 
* AvatarImg is the folder and a qrc is created  
* Click on and enter the path (Mention the path) 
* Click on to select the images of Avatar.  
* I have used QLabel for the Text the Model says, Flight Log and Console Log.  
* Used Css to make the text white.  
 
	QLabel{ 
	color:white; 
	} 
 
* Used Table Widget for Count and Labe, Double in the Table Widget will allows you to edit, I have added two columns and selected the background color of text as white.  
* Go to property editor and off verrticalscrollbarpolicy and horizontalscrollbarpolicy 
* I have used QPush Button for NotWhatIwasthinking, Execute and Keep Drone Alive.  
* Applied CSS  

	QPushButton { 
	background-color: rgb(36, 44, 77); /* Default background color */ 
	color: white; 
	border: none; 
	} 

	QPushButton:hover { 
	background-color: white; /* Change background to white on hover */ 
	color:black; 
	} 
 
* Applying CSS for Not what I was thinking.  
* For the White Space bar I have selected the QTextEdit and applied CSS 
   
	QTextEdit{ 
	background-color: white; 
	} 
  
* I have used QLabel for the Text Flight Log and Console Log. 
* Used Css to make the text white.  

	QLabel{ 
	color:white; 
	} 

* After Applying CSS 
* Used Text Edit for Flight Log space and Console Log space  
* Text edit for flight log 
* On the verticalscrollbarpolicy for flightlog space and console log space. 
* Used Table Widget for Prediction Count, Server Prediction and Prediction Label, Double in the Table Widget will allows you to edit, I have added three columns and selected the background color of text as white.  
* Go to property editor and on verticalscrollbarpolicy and off horizontalscrollbarpolicy 
* Change the UI file to python file  
* After loading the files  
* Select the brain.png file 
 
	QPushButton { 
	background-color: rgb(36, 44, 77); /* Default background color */ 
	background-image: url(:/Images/Avatar/brainwave-prediction-app3/images3/brain.png); 
	color: white; 
	border: none; 
	} 
	 
	QPushButton:hover { 
	background-color: white; /* Change background to white on hover */ 
	color: black; 
	} 

* I have used QLabel for the Text the Model says, Flight Log and Console Log.  
* Used Css to make the text white.  
 
	QLabel{ 
	color:white; 
	} 
 
* Used Table Widget for Count and Labe, Double in the Table Widget will allows you to edit, I have added two columns and selected the background color of text as white.  
* Go to property editor and off verrticalscrollbarpolicy and horizontalscrollbarpolicy 
* I have used QPush Button for NotWhatIwasthinking, Execute and Keep Drone Alive.  
* Applied CSS  
 
	QPushButton { 
	background-color: rgb(36, 44, 77); /* Default background color */ 
	color: white; 
	border: none; 
	} 
	 
	QPushButton:hover { 
	background-color: white; /* Change background to white on hover */ 
	color:black; 
	} 

* Applying CSS for Not what I was thinking.  
* For the White Space bar I have selected the QTextEdit and applied CSS 
 
	QTextEdit{ 
	background-color: white; 
	} 

* I have used QLabel for the Text Flight Log and Console Log. 
* Used Css to make the text white.  
 
	QLabel{ 
	color:white; 
	} 
 
* After Applying CSS 
* Used Text Edit for Flight Log space and Console Log space  
* Text edit for flight log 
* On the verticalscrollbarpolicy for flightlog space and console log space. 
* Used Table Widget for Prediction Count, Server Prediction and Prediction Label, Double in the Table Widget will allows you to edit, I have added three columns and selected the background color of text as white.  
* Go to property editor and on verticalscrollbarpolicy and off horizontalscrollbarpolicy 
* Change the UI file to python file  
* Python file added in the folder AvatarGUI3 
* Open the file AvatarGUI3BrainwaveReading.py and execute in from the terminal. 
* The Python file executed without errors 
* I have added 4 functions  
* Execute the command pyrcc5 AvatarImages.qrc -o AvatarImages_rc.py to change the .qrc to .py file  
* Append the line import AvatarImages_rc in your ui generated py file.  
* I have added the functions like read_mind, execute_prediction, connect_drone, not_thinking, use_brainflow and handle_brainwave_action. 
* Created a new python file to call the Avatar GUI3 tabs like Brainwave Prediction, Manual Drone Control and Transfer Data. 
* I have updated the path of manual_drone_control_module and transfer_file_module according to my saved path. 
* Declared the path of ui file and calling the function  
