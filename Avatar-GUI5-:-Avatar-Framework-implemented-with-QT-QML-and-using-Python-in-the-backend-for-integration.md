
Please find our Avatar Framework implemented with QT/QML and using Python in the backend for integration.

We have 8 tabs:

1. Read Brain
2. Manual Drone Control
3. Manual NAO Control
4. Artificial Intelligence 
5. Brainwave Visualization
6. File Shuffler
7. Cloud Computing 
8. Developers



***

### 1. Read Brain

This Tab is responsible for reading and interpreting brain signals. It displays predictions in real-time, showing what the system thinks the user intends to do, like moving the drone forward or backward. Users can manually correct predictions if needed using the ‘Not what I was thinking…’ button, or confirm the action using ‘Execute’. This tab also connects directly to the drone control, so recognized commands are sent immediately. Essentially, it provides a seamless interface between brain activity and drone operation, combining automated predictions with user feedback for accurate control.”

<img width="1201" height="804" alt="image" src="https://github.com/user-attachments/assets/39ffa7ac-f68c-4ced-a963-c4132beeeae7" />

### 2. Manual Drone Control 

Manual Drone Control interface lets users control the drone commands by selecting icons that represent the desired actions. Each action, like up, down, forward, backward, left, or right, moves the Tello drone by 30 cm in the respective direction. Rotational actions, turn_left and turn_right, rotate the drone by 45 degrees.

Special commands such as takeoff, land, and connect handle the drone’s basic operations, while stream starts the camera feed if the camera controller is available. The go_home method moves the drone backward and upward by 50 cm each to return approximately to its home location while avoiding obstacles.

For every executed action, a message is emitted to the log, providing real-time feedback on the drone’s status. This setup allows the backend to process commands from brainwave predictions, GUI buttons, or other sources seamlessly.

Additionally, the interface includes advanced maneuver commands such as flip_forward, flip_back, flip_left, and flip_right. These commands trigger 360-degree aerobatic flips in their respective directions, allowing for more complex drone movement and demonstration capabilities. Safety checks—such as battery level, altitude, and clearance—are handled by the backend before executing these flips to ensure stable performance. Together, these controls give users a complete and intuitive system for both basic navigation and advanced aerial actions.


<img width="1437" height="808" alt="image" src="https://github.com/user-attachments/assets/529e82a8-9c8e-4bbe-8364-0091d952a8f8" />


### 3. Manual NAO Control 

The Manual NAO Control provides a user interface for operating the NAO robot, featuring a 3D viewer of the NAO model and movement controls such as Forward, Backward, Left, Right, Takeoff, and Land. Each button is linked to a predefined function that updates the 3D model’s position or rotation through animations to simulate motion, while simultaneously sending commands to the actual NAO robot via IP and Port. Vertical actions like Takeoff and Land adjust the model’s height, rotation buttons change its orientation, and all actions are logged in real time in the console.

<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/67930521-9e2c-4d22-a1e7-6342c6f70150" />

### 4. Artificial Intelligence 

 Artificial Intelligence Tab will have all functionality related to A.I./M.L. in one tab. The tab will allow the user to choose to deploy or train the model. The [ Deploy ] option will be the default. And according to the Machine Learning model selected, if the user chose to [ Train ], then the Parameters will with TextInput field become active [ ON ], with the list of parameter applicable to that type of model.


<img width="1440" height="59" alt="image" src="https://github.com/user-attachments/assets/b4169cc5-e7b6-4a58-8fbb-0f604e03aefa" />
<img width="1440" height="872" alt="image" src="https://github.com/user-attachments/assets/d7c41b7d-8865-4999-aa33-458ff0191778" />


### 5. Brainwave Visualization 

Brainwave Visualization This feature reads EEG signals from CSV files, reshapes and groups them to identify trends, and applies polynomial regression to generate predictive plots. After new brainwave readings, configuration changes, or reconnections are made it.. Ensures the QML UI reflects the latest backend data. If a brainwave prediction, drone command, or data update fails, rollback() restores the last known good state. Prevents inconsistent data or crashes in the GUI. The backend first runs check_plots_exist() to verify if the required plot PDFs for rollback and refresh exist. If any files are missing, it automatically runs controller.py to generate new PDFs. Once the files are ready, they are converted into images and loaded into the GUI. In short, if PDFs exist, they’re loaded; if not, the system creates them before displaying the plots.

<img width="1440" height="800" alt="image" src="https://github.com/user-attachments/assets/d9aa3b25-d604-431d-957a-bff9bd0b9f76" />

### 6. File Shuffler 

It organizes files in the data folder by renaming them uniquely, updating timestamps and moving files into the correct category folders. It ensures proper file management and avoids conflicts. The unify_thoughts() function is triggered when a user selects a directory in the GUI. It cleans the selected path, then calls a helper function to move and consolidate all .txt brainwave data files from multiple subfolders into one unified directory, returning a status message to the interface. The remove_8_channel() function removes any unwanted 8-channel EEG data files from the selected folder to keep only the needed data. The run_file_shuffler_program() functions organizes files in the data folder by renaming them uniquely, updating timestamps and moving files into the correct category folders. It ensures proper file management and avoids conflicts.

<img width="1439" height="807" alt="image" src="https://github.com/user-attachments/assets/69ebfb8a-59bc-4ac2-985d-7f86165e2195" />

### 7. Cloud Computing 

Transfer Data Tab facilitates SFTP file transfers, enabling users to enter connection details, upload files, and save or load configuration settings. Users provide the server IP, username, and password, and optionally select a private key for SFTP authentication. They choose local (source) and remote (target) directories for file transfer, with an option to ignore the host key check. The interface allows saving, loading, or clearing configurations, and finally uploading files to the remote server.

<img width="1438" height="802" alt="image" src="https://github.com/user-attachments/assets/b39be5a3-00c5-48a4-8719-8147c355a602" />

### 8. Developers 

The Developers Tab displays information about all project contributors and their related work. It lists the developers who have made commits to the repository and shows the tickets or issues each developer has worked on. This tab helps visualize contribution activity and provides quick insights into team participation and workload distribution. Identifies top 15 contributors in a Git project, assigns them into Gold, Silver, and Bronze tiers, saves their data, and generates bar charts showing their commit counts. The Developers Log()lists all developers who have contributed to the project by analyzing the Git commit history, excluding predefined accounts. The Ticket by Developer Log scans all commit messages and provides the details of tickets each contributor worked on Together, they provide an overview of team contributions and issue involvement for the Developers Tab.


<img width="1440" height="59" alt="image" src="https://github.com/user-attachments/assets/b4169cc5-e7b6-4a58-8fbb-0f604e03aefa" />
<img width="1440" height="862" alt="image" src="https://github.com/user-attachments/assets/fc40bce1-5dc6-41ab-9794-6200d291cc36" />



