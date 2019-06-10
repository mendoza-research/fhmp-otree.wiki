# Project Setup with PyCharm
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
![PyCharm Clone Repository](https://user-images.githubusercontent.com/1064036/59183056-1cce3080-8b20-11e9-8a47-51cd5d2bd87b.png)

Select "Yes". 
This will download the files and open the project. 

![Clone Confirm](https://user-images.githubusercontent.com/1064036/59183085-23f53e80-8b20-11e9-8b37-19444146faca.png)

![Project Window](https://user-images.githubusercontent.com/1064036/59183111-2bb4e300-8b20-11e9-86a0-6d1e442f9d75.png)

### Step 4: Create a Python virtual environment for oTree to run in
This creates an isolated Python workspace for FHMP that won't affect your other Python projects. 

Go to File - Settings. 

![PyCharm Menu](https://user-images.githubusercontent.com/1064036/59183131-340d1e00-8b20-11e9-9583-38b03957103f.png)

Go to Project: fhmp -> Project Interpreter. 

![PyCharm Settings](https://user-images.githubusercontent.com/1064036/59183144-3bccc280-8b20-11e9-895e-6bbcea18f83a.png)

Click on the "Settings" sign on the right, and select "Add". 
![Project Interpreter](https://user-images.githubusercontent.com/1064036/59186007-ae40a100-8b26-11e9-8b75-115e1c6d1497.png)

![Add](https://user-images.githubusercontent.com/1064036/59186018-b7ca0900-8b26-11e9-9c4c-a7a674f3a6e0.png)


Default values should have been filled out for you. Click on "OK". 

![Virtualenv Settings](https://user-images.githubusercontent.com/1064036/59186031-bef11700-8b26-11e9-873f-7fd9a735c335.png)

![Creating venv](https://user-images.githubusercontent.com/1064036/59186042-c57f8e80-8b26-11e9-936b-63222e102119.png)

Once the new environment has been created, click "OK". 

![Created New Environment](https://user-images.githubusercontent.com/1064036/59186057-cadcd900-8b26-11e9-93c0-89894be9ef20.png)

### Step 5: Install required packages and test run the program

On the bottom part of the PyCharm window, click on Terminal. 

![Open Terminal](https://user-images.githubusercontent.com/1064036/59186263-49397b00-8b27-11e9-8b58-a45e6a350b91.png)

If the new environment has been successfully created, you should see (env) in front of the directory. 

![Empty Terminal](https://user-images.githubusercontent.com/1064036/59186270-4e96c580-8b27-11e9-882c-f57874e1b7eb.png)


Type the following command and press enter:
```bash
pip3 install -r requirements.txt
```
This will take a few minutes. 

![Terminal Command](https://user-images.githubusercontent.com/1064036/59186284-58202d80-8b27-11e9-88f0-756e0284a5a1.png)

Once installation is complete, type in the command below:
`otree devserver`

![otree devserver](https://user-images.githubusercontent.com/1064036/59186304-5fdfd200-8b27-11e9-88b3-ca64f827ba42.png)

Open up a browser and go to the URL specified in PyCharm's command line (http://localhost:8000).

![Browser Window](https://user-images.githubusercontent.com/1064036/59186648-412e0b00-8b28-11e9-8dcd-0c90686328c6.png)

### Step 6: Making changes and restarting the dev server

If you make any changes to code in PyCharm, please restart the dev server in the PyCharm terminal by presssing `Ctrl+C`, and running `otree devserver` command again. 

![Restart Server](https://user-images.githubusercontent.com/1064036/59186442-b5b47a00-8b27-11e9-8988-fd5bdc31378b.png)