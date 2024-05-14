# Installing PMET on Windows 10

## Install PMET
1. **Installing Python** - Follow the instructions to download [Python 3.10](https://www.python.org/downloads/) or newer. When installing Python be sure to check the box that says "Add Python to PATH" or add Python to environment variable.
2. **Downloading the program** - Navigate to the [main Github page](https://github.com/Quorum-Code/photo-metadata-extractor-tool), click the green `Code` button, then at the bottom click `Download ZIP`.
3. **Choosing the program location** - Move the ZIP to a dedicated folder where you'd like the program to be.
4. **Unzipping the program** - You can do this by right-clicking the ZIP and then click `Extract all...`.
5. **Opening the Command Line** - In the windows file-explorer navigate to the PMET program folder which contains `main.py` and right-click then select `Open in Terminal`.
6. **Installing program libraries** - Type `pip install -r requirements.txt` and press enter to run the command, this may take a minute. (If you get an error try adding
`--user` to the end of the command, this installs the libraries to the current user.)

## Install MLM
Follow instructions [here](https://github.com/Quorum-Code/photo-metadata-extractor-tool/wiki/Installing-Machine-Learning-Models).

## Run PMET

1. Open the command line interface in the PMET folder, from the file explorer right-click within the window, but not on a file or folder, and select `Open in Terminal`.
2. Type `python main.py` in the command line and press enter to run the program.
