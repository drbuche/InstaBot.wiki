# Mac OSX Installation Tutorial

### Requirements
- python 3 with pip
- scrapy
- selenium
- your favorite webdriver (firefox highly recommended)

### Setup
```sh
# clone repository
git clone https://github.com/drbuche/InstaBot.git

# go to the cloned folder
cd InstaBot

# grant permissions
chmod +x scrapy_twitter.py
chmod +x main_bot.py
```

### Install Requirements
**note: if you don't have python installed, you can install using [Homebrew](https://brew.sh).**

```sh
# install python3 (if you don't have)
brew install python@3.8

# note: if you have python 2 installed, should you use pip3 instead of pip.
# upgrade pip to the latest version (optional)
pip install --upgrade pip

# install selenium
pip install selenium

# install scrapy
pip install scrapy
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