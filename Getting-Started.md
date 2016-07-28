# Speech Installation Instructions

##Installation
1. Install missing packages:
  - `sudo apt-get install espeak`
  - `sudo apt-get install python-espeak`
  - `sudo apt-get install python-pyaudio`
  - You can test speak by running this command `espeak -v en "Hello i am espeak"`

2. Install sphinxbase
  1. Download the sphinxbase package from here:
[https://sourceforge.net/projects/cmusphinx/files/sphinxbase/5prealpha/](https://sourceforge.net/projects/cmusphinx/files/sphinxbase/5prealpha/)
  2. Set up sphinxbase by following the tutorial [here](https://github.com/cmusphinx/sphinxbase).
    - You may also choose to clone pocketsphinx and sphinxbase from the github links above instead of downloading them first. 

3. Install pocketsphinx
  1. Download the pocketsphinx package from here: [https://sourceforge.net/projects/cmusphinx/files/pocketsphinx/5prealpha/](https://sourceforge.net/projects/cmusphinx/files/pocketsphinx/5prealpha/)
  2. Set up pocketsphinx by following the tutorial [here](https://github.com/cmusphinx/pocketsphinx).

4. Set up the speech package
  1. Add the following line to your ~/.bashrc file:
    - `export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib`
  2. "Install" the package by adding a link to the speech package from your workspace.
    - git clone the `hlpr_speech repo` into ~/Software
    - e.g. `ln -s ~/Software/hlpr_speech/ ~/YOUR_WORKSPACE_NAME/src/`
  3. Run `catkin_make` from your workspace folder.

##OPTIONAL - Creating a dictionary for the speech commands
  1. Add the commands to the kps.txt file
  
  2. Go to the following link and generate the .dic and .lm file. Replace the previous files with the new ones and rename them 6858.dic and 6858.lm respectively.
     - `http://www.speech.cs.cmu.edu/tools/lmtool-new.html`

##Running speech recognition
1. To run the publisher node: `rosrun hlpr_speech_recognition speech_recognizer`

2. To run the listener node: `rosrun hlpr_speech_recognition speech_listener`

3. To run the speech commands interface (GUI): `rosrun hlpr_speech_recognition speech_gui`

***** `NOTE: Only launch speech_recognizer or speech_gui. Do not launch them at the same time as they have the same functionality`

##Debugging
If either rosrun command doesn't work, then try the following:
1. Check if your PYTHONPATH is set up right.

2. Go to hlpr_speech_recognition/bin/ folder and make the nodes executable by typing:
  - `chmod u+x speech_recognizer`
  - `chmod u+x speech_listener`
  - `chmod u+x speech_gui`


