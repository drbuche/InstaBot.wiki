
# Windows Installation Tutorial

### Requirements
- Python 3 
- Scrapy
- selenium
- Your favorite Webdriver (firefox highly recommended)
- Windows 


### Setup
```sh
# clone repository or download the file folder by clicking on the green button written "CODE".
git clone https://github.com/drbuche/InstaBot.git

# go to the cloned folder - ex:
cd C: \Users\Download\instabot

```

### Install Requirements
- Download [Python](https://www.python.org/downloads/) and install. (remember to check the Path option)
- Download [Anaconda](https://www.anaconda.com/products/individual).
    - After installing, open the Anaconda Prompt (anaconda3) and enter the command:
```sh
# note: if you have python 2 installed, should you use pip3 instead of pip.
# You can use this command to install all dependencies automatically.
# Open the terminal in the Instabot folder, which contains the 'requirements.txt' file and type: 

cd C: \Users\Download\instabot

# upgrade pip 
pip install --upgrade pip
-m pip install --upgrade pip

pip3 install --upgrade pip
-m pip3 install --upgrade pip

# install requirements
conda install --file requirements.txt

# if conda command not works, try:
pip install -r requirements.txt
pip3 install -r requirements.txt

```
- If you have a problem if automatically install, do the manual installation.

```sh
# Note: if you still have a problem, change the term conda to pip or pip3

pip3 install --upgrade pip
pip install --upgrade pip

conda install scrapy
conda install selenium
conda install Scrapy
conda install python-i18n
conda install PyYAML

```   

- All procedures related to commands of the topic [Using!](https://github.com/drbuche/InstaBot/wiki/EN_04---Using!), must be performed within this prompt.
- You can perform all InstaBot commands within this Conda prompt.


### **Without Anaconda. (not recommended)**

```sh
# note: if you have python 2 installed, should you use pip3 instead of pip.
# upgrade pip to the latest version (optional)
pip install --upgrade pip
-m pip install --upgrade pip

pip3 install --upgrade pip
-m pip3 install --upgrade pip

```

- Dependencies

```sh
# You can use this command to install all dependencies automatically.
# Open the terminal in the Instabot folder, which contains the 'requirements.txt' file and type: 

pip install -r requirements.txt

pip3 install -r requirements.txt

```

- If you have a problem if automatically install, do the manual installation.
```sh
# Note: if you have python 2 installed, you may need to use pip3 instead of pip.

# Install selenium
pip install selenium
pip3 install selenium

# Install scrapy
pip install scrapy
pip3 install scrapy

# Install PyYAML
pip install PyYAML
pip3 install PyYAML

# Install i18n
pip install python-i18n
pip3 install python-i18n

```




    
### Install WebDriver

- Download the Webdriver for the browser: [Chrome](https://chromedriver.chromium.org/downloads) or [Firefox](https://github.com/mozilla/geckodriver/releases).
    
    - Make sure that the version of Webdriver is compatible with that of your browser!
    - If you have a problem with any browser, try another.
    - **I indicate the use of Firefox, as Chrome has some compatibility problems with the 'Comment' mode.** 
    - Move the Webdriver (only the driver and not the folder!) to the Instabot folder, that contains the file requirements.txt.