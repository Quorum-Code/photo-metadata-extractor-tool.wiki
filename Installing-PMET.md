# Installing PMET on Windows 10

## Downloading MLM
1. **Downloading the MLM Folder** - The download may take some time so it can be faster to download the Machine Learning Models in the background while installing PMET. Download the zip file [here](https://drive.google.com/drive/folders/1EvH1aL8d_8VqJwwJUmKugNbUAYCtS93L).

## Installing PMET
### 1. **Installing Python**
Follow the instructions to download [Python 3.11](https://www.python.org/downloads/release/python-3119/). When installing Python be sure to check the box that says "Add Python to PATH" or add Python to environment variable.

![install-python](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/a7d3957d-6537-42ee-bf5b-125ed9be0ddc)

***

### 2. **Downloading the program**
Navigate to the [main Github page](https://github.com/Quorum-Code/photo-metadata-extractor-tool), click the green `Code` button, then at the bottom click `Download ZIP`.

***

### 3. **Choosing the program location**
Move the ZIP to a dedicated folder where you'd like the program to be. 

***

### 4. **Unzipping the program**
You can do this by right-clicking the ZIP and then click `Extract all...`. Leave the file explorer open, we need to copy the folder location for the next step.

***

### 5. **Opening the Command Line**
Press the Windows key or click the Windows search bar then type `cmd` and click `Command Prompt`.

![open-cmd](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/84419131-471f-4eb6-bcfa-4e6593d6b902)

***

### 6. **Moving to the program folder**
Within the command prompt type `cd` add a space. Then from the file explorer copy the program location and paste it into the command prompt and press enter to run the command.

|Instruction|Photo Example|
|-|-|
|*Where to click to get the folder path*|![copy-file-path](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/22eeafae-1038-4029-8c42-3d197d4fdc79)|
|*The folder path*|![copy-file-path-result](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/555ee87d-5ba3-4ae6-94ed-d3b63244b72a)|
|*Command within the command line interface*|![move-cmd](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/9a8b84ef-fdee-48c4-955a-2b466fb1ae54)|


***

### 7. **Installing program libraries**

In the command line type `pip install -r requirements.txt` and press enter to run the command, this may take a minute. (If you get an error try adding `--user` to the end of the command, this installs the libraries to the current user.)

*If the program cannot start, type `pip install -e . --user` in the command line and press enter to run the command.*

***

### 8. **Verify the Program Runs**
Within the command line type `python main.py` and press enter. It may take a moment to start up, but should open a window similar to the image below.

*Note: the program can be opened now but the photo extraction process will not work until the machine learning models have been installed.*

![image](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/2a2ab974-d632-4954-8135-da80069474f2)

## Installing MLM



Follow instructions [here](https://github.com/Quorum-Code/photo-metadata-extractor-tool/wiki/Installing-Machine-Learning-Models).