*   If you want to use prerecorded data with the program, select playback mode in OpenBCI and open the avatar programs like normal
    *   ![image](https://github.com/3C-SCSU/Avatar/assets/45105509/64de72a2-3893-4b75-89de-e26377ebbe86)
*   If you want to use live data from the headset, follow these instructions instead (it is highly recommended that you use Linux for this!):
    *   Open [brainwave-prediction-app/client/brainflow1.py](https://github.com/3C-SCSU/Avatar/blob/main/brainwave-prediction-app/client/brainflow1.py)
    *   Go to the function "read\_from\_board"
    *   Comment out the following lines near the top of the function
        *   params = BrainFlowInputParams()
        *   board = BoardShim(BoardIds.SYNTHETIC\_BOARD.value, params)
        *   ![image](https://github.com/3C-SCSU/Avatar/assets/45105509/31e3ebfd-90a4-4dd4-883c-030e32849d31)
    *   Uncomment the following lines near the top of the function
        *   params = BrainFlowInputParams()
        *   params.serial\_port = "/dev/ttyUSB0"
        *   board = BoardShim(BoardIds.CYTON\_DAISY\_BOARD.value, params)
        *   ![image](https://github.com/3C-SCSU/Avatar/assets/45105509/788708f0-9a86-4792-bf9d-86291595edbe)
    *   Go to the OpenBCI GUI, select "Cyton", select “Serial (from Dongle)”, set the channel count to 16, and press the manual button in the "serial connect" box
        *   ![](https://33333.cdn.cke-cs.com/kSW7V9NHUXugvhoQeFaf/images/43e225279e931d9aaf787591e2e3c227822110326347fbcf.png)
    *   Choose the serial/com port that the dongle is using and copy the name. It usually looks something like "/dev/ttyUSB0"
    *   Replace the existing string in the following line to match the one you copied
        *   params.serial\_port = "COPIED VALUE GOES HERE"
        *   ![image](https://github.com/3C-SCSU/Avatar/assets/45105509/25f10016-fc2a-4fd7-92b6-02088575124e)