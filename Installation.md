The software is [available](https://github.com/mimurrayy/OES-toolbox/releases/latest) for Windows, Linux and MacOS (M-Series). The executables can be installed as usual for the respective platform and will contain everything you need to run the software.
> [!NOTE]
> Running the line identification module requires an internet connection.

The **Windows** installer is currently not digitally signed, which means that you will see an error after starting the installation. A screen will pop up informing you that the information was blocked. Clicking 'more information' will reveal a 'run anyway' button, which you can use to install the program. After that, you can proceed with the installation. I recommend choosing 'Install just for me' when the question comes up.

Similarly, the installation will be blocked on modern version of **MacOS** for the same reason. To allow the installation, go to setting -> Privacy & Security where the app should be listed. Click open -> Open Anyway and then supply your password. More infos can be found [here](https://support.apple.com/en-gb/guide/mac-help/mh40616/mac).




## Manual Installation for Development
Install the required dependencies using pip:
``` 
pip install owlspec moose-spectra pyqtgraph PyQt6 sif-parser file-read-backwards matplotlib
```

Then, [download](https://github.com/mimurrayy/OES-toolbox/releases/latest) and unpack the source code into a folder. Open a terminal in this folder and run the software:
``` 
python OES-toolbox.py
``` 
