## Dependencies

You need the following installed:

* Install [Java JRE 8](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)
* Install [SikuliX 1.1.1](http://nightly.sikuli.de/) (Nightly; latest tested stable vesion is [sikulixsetup-1.1.1-20170115](https://oss.sonatype.org/content/groups/public/com/sikulix/sikulixsetup/1.1.1-SNAPSHOT/sikulixsetup-1.1.1-20170115.001619-83-forsetup.jar)) with options 1 (Pack 1) and 3 (Tesseract OCR) selected

You may need to install Tesseract manually if you are on a Unix environment. Necessary steps are detailed in the section below.

## Installation
### Windows
1. Install Java and Sikuli as needed
2. Clone this project somewhere
3. Modify `config.ini` to fit your needs
4. Open KanColle in your favorite program (default: Chrome) and go to the Home screen
5. Run kancolle_auto from the command prompt: `java -jar <path_to_sikuli>\sikulix.jar -r <path_to_kancolle_auto>\kancolle_auto.sikuli`

### Unix (Ubuntu/Debian-based)
1. Install Java and Sikuli as needed
2. Install additional packages: `apt-get install wmctrl xdotool tesseract-ocr`
    * Make sure that you have the `tessdata` folder in the `/usr/local/share/` directory. For example, if tesseract-ocr installed to `/usr/share/`, move it over to the correct directory using the command `sudo cp -rpf /usr/share/tesseract-ocr/tessdata /usr/local/share/tessdata`
3. Clone this project somewhere
4. Modify `config.ini` to fit your needs
5. Open KanColle in your favorite program (default: Chrome) and go to the Home screen
6. Run kancolle_auto from the terminal: `java -jar <path_to_sikuli/sikulix.jar -r <path_to_kancolle_auto>/kancolle_auto.sikuli`

### Tips and Tricks
1. You can create a batch/bash file to launch kancolle_auto with ease
    * For Windows: 
        ```
        @ECHO off
        java -jar <path_to_sikuli>\sikulix.jar -r <path_to_kancolle_auto>\kancolle_auto.sikuli
        ```
        Save the file as <filename>.bat in your favorite space (I prefer desktop/KCV folder for easy access).

    * For Linux (method 1):
        ```
        #!/bin/bash
        java -jar <path_to_sikuli>/sikulix.jar -r <path_to_kancolle_auto>/kancolle_auto.sikuli
        ```
        Save the file as <filename>.sh in your favorite space. Open terminal, open the bash file location, and run: `chmod u+x <filename>.sh` (allows for double-click and execution of the script).

    * For Linux (method 2): You can create an alias for the command in your `.bashrc` file or its equivalent like so:
        ```
        alias kancolle-auto='java -jar <path_to_sikuli>/sikulix.jar -r <path_to_kancolle_auto>/kancolle_auto.sikuli'
        ```
        Just run the alias `kancolle-auto` from any terminal window (works best if the above paths are absolute paths) to run!

2. If kancolle_auto consistently crashes, please run the script with the debug option `-d 3` to help find the error: `java -jar <path_to_sikuli>/sikulix.jar -r <path_to_kancolle_auto>\kancolle_auto.sikuli -d 3`. This more-detailed log also helps with debugging when opening a new issue.