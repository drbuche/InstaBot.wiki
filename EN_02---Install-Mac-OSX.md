# Mac OSX Installation Tutorial

### Requirements
- Python 3 with pip
- Scrapy
- Selenium
- Your favorite webdriver (firefox highly recommended)
- Mac OSX

### Setup
```sh
# clone repository or download the file folder by clicking on the green button written "CODE".
git clone https://github.com/drbuche/InstaBot.git

# Go to the cloned folder - ex:
cd ~/Downloads/instabot/instabot

# grant permissions
chmod +x scrapy_twitter.py
chmod +x __main__.py
```

### Install Requirements
**note: if you don't have python installed, you can install using [Homebrew](https://brew.sh).**

```sh
# install python3 (if you don't have)
brew install python@3.8

# note: if you have python 2 installed, should you use pip3 instead of pip.
# upgrade pip to the latest version (optional)
pip install --upgrade pip

```

- Dependencies

```sh
# You can use this command to install all dependencies automatically.
# Open the terminal in the Instabot folder, which contains the 'requirements.txt' file and type: 

sudo apt-get update

sudo apt install python-pip
sudo apt install python3-pip

pip install --upgrade pip
pip3 install --upgrade pip

pip install -r requirements.txt

pip3 install -r requirements.txt


```

- If you have a problem if automatically install, do the manual installation.

```sh
# Note: if you have python 2 installed, should you use pip3 instead of pip.
# Upgrade pip to the latest version (optional)
pip install --upgrade pip

# Install selenium
pip install selenium

# Install scrapy
pip install scrapy

# Install PyYAML
pip install PyYAML

# Install i18n
pip install python-i18n
```
---

### Install WebDriver

#### Firefox (recommended)
```sh
# download firefox webdriver
wget https://github.com/mozilla/geckodriver/releases/download/v0.27.0/geckodriver-v0.27.0-linux64.tar.gz

# unzip the file
tar -xvf geckodriver-v0.27.0-linux64.tar.gz

# move the file to bin path
sudo mv geckodriver /usr/local/bin
```
#### Chrome
```sh
# download chromedriver
wget https://chromedriver.storage.googleapis.com/86.0.4240.22/chromedriver_linux64.zip

# unzip the file
unzip chromedriver_linux64.zip

# move the file to bin path
sudo mv chromedriver /usr/local/bin

```

### Installation WebDriver - For other browser versions.

- Download the Webdriver for the browser: [Chrome](https://chromedriver.chromium.org/downloads) or [Firefox](https://github.com/mozilla/geckodriver/releases).
    
    - Make sure that the version of Webdriver is compatible with that of your browser!
    - If you have a problem with any browser, try another.
    - **I indicate the use of Firefox, as Chrome has some compatibility problems with the 'Comment' mode.** 
    - Move the Webdriver (only the driver and not the folder!) to `/usr/local/bin`.
```sh
# unzip the file
unzip drivername.zip

# move the file to bin path
sudo mv drivername /usr/local/bin

```