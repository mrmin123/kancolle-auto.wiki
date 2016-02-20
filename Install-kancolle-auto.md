## Dependencies

You need the following installed:

* Python 2.7.x
* Sikuli 1.0.x (not 1.1.x!) with options 2 and 5
* Java JRE 8

You may need to install additional programs depending on your environment. Necessary steps are detailed in the section below.

## Installation
### Windows
1. Install Python, Java JRE 8, and Sikuli (options 2, 5) as needed
    * Make sure that you have the `tessdata` folder in the `libs` folder of your Sikuli directory. If it's missing, try deleting the `libs` folder so Sikuli re-generates the folder with the `tessdata` files. If that still doesn't work, try re-installing Sikuli with options 1 and 5 checked, run the IDE (this should generate the `tessdata` folder), and then move it out of the `libs` folder, then reinstall Sikuli with options 2 and 5 checked
2. Clone this project somewhere
3. Modify `config.ini` to fit your needs
4. Open KanColle in your favorite program (default: Chrome) and go to the Home screen
5. Run kancolle_auto from the command prompt: `java -jar <path_to_sikuli>\sikuli-script.jar -r <path_to_kancolle_auto>\kancolle_auto.sikuli`

### Ubuntu
1. Install Python, Java JRE 8, and Sikuli (options 2, 5) as needed
2. Install additional packages: `apt-get install wmctrl xdotool tesseract-ocr`
    * Make sure that you have the `tessdata` folder in the `/usr/local/share/` directory. For example, if tesseract-ocr installed to `/usr/share/`, move it over to the correct directory using the command `sudo cp -rpf /usr/share/tesseract-ocr/tessdata /usr/local/share/tessdata`
3. Clone this project somewhere
4. Modify `config.ini` to fit your needs
5. Open KanColle in your favorite program (default: Chrome) and go to the Home screen
6. Run kancolle_auto from the terminal: `java -jar <path_to_sikuli/sikuli-script.jar -r <path_to_kancolle_auto>/kancolle_auto.sikuli`

###Tips and Tricks
1. You can create a batch/bash file to launch kancolle_auto at ease
    * For Windows: 
`@ECHO off
java -jar <path_to_sikuli>/sikuli-script.jar -r <path_to_kancolle_auto>\kancolle_auto.sikuli`

       Save the file as <filename>.bat on your favorite space (I prefer desktop/KCV folder for easy access)

    * For Linux:
`#!/bin/bash
java -jar <path_to_sikuli>/sikuli-script.jar -r <path_to_kancolle_auto>\kancolle_auto.sikuli`

       Save the file as <filename>.sh on your favorite space

       Open terminal and open the bash file location, run: `chmod u+x <filename>.sh` (allow to double-click and execute the script)

2. In case of kancolle_auto consistently crash, you can run the script with the debug option `-d 2` to find the error:
 
   `java -jar <path_to_sikuli>/sikuli-script.jar -r <path_to_kancolle_auto>\kancolle_auto.sikuli`