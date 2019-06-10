# Project Setup with PyCharm and Git

You can use any code editor that supports Python, but this article assumes that you'll be using the PyCharm community version.

## Steps
### Step 1: Download & install git bash for windows 
[https://gitforwindows.org/](https://gitforwindows.org/)

### Step 2: Download & install PyCharm community
Community (free) version has everything you need for oTree development.
[https://www.jetbrains.com/pycharm/download/](https://www.jetbrains.com/pycharm/download/)

### Step 3: Open PyCharm and clone project from Git Repository
If you have a previous project open, close the current project. 
<br /><br />
![Close Project](https://user-images.githubusercontent.com/1064036/59182751-57839900-8b1f-11e9-8304-e9b583aa4601.png)
<br />
If not, proceed to the next step.
Select "Check out from Version Control" - "Git". <br />
![PyCharm](https://user-images.githubusercontent.com/1064036/59182798-80a42980-8b1f-11e9-8af6-6d07b8ceab00.png)
<br />
In the "URL" input, paste this link - https://github.com/subwaymatch/fhmp
Click "Clone". 

image.png

Select "Yes". 
This will download the files and open the project. 

image.png

image.png


***

Step 4: Create a Python virtual environment for oTree to run in
This creates an isolated Python workspace for FHMP that won't affect your other Python projects. 

Go to File - Settings. 

image.png

Go to Project: fhmp -> Project Interpreter. 

image.png

Click on the "Settings" sign on the right, and select "New". 
image.png

image.png


Default values should have been filled out for you. Click on "OK". 

image.png

image.png

Once the new environment has been created, click "OK". 
image.png


***

Step 5: Install required packages and test run the program

On the bottom part of the PyCharm window, click on Terminal. 

image.png

If the new environment has been successfully created, you should see (env) in front of the directory. 
image.png

Type the following command and press enter:
pip3 install -r requirements.txt
This will take a few minutes. 

image.png


Once installation is complete, type in the command below:
otree devserver

image.png


Open up a browser and go to the URL specified in PyCharm's command line. 
(http://localhost:8000)

image.png


***
Step 6: Making changes and restarting the dev server

If you make any changes to code in PyCharm, please restart the dev server in the PyCharm terminal by presssing Ctrl + C, and running "otree devserver" command again. 

image.png

If you see the oTree page in the browser, you're good to go!

