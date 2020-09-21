
# Windows Installation Tutorial

### Requirements
- Python 3 with pip or download the file folder by clicking on the green button written "CODE".
- Scrapy
- selenium
- Your favorite Webdriver (firefox highly recommended)
- Windows 


### Setup
```sh
# clone repository
git clone https://github.com/drbuche/InstaBot.git

# go to the cloned folder - ex:
cd C: \Users\Download\instabot\instabot

```

### Install Requirements
- Download [Python](https://www.python.org/downloads/) and install. (remember to check the Path option)

```sh
# note: if you have python 2 installed, should you use pip3 instead of pip.
# upgrade pip to the latest version (optional)
pip install --upgrade pip
-m pip install --upgrade pip

# install selenium
pip install selenium

# install scrapy
pip install scrapy
```
   

- If you have problems installing Scrapy, you should download [Anaconda](https://www.anaconda.com/products/individual).
    - After installing, open the Anaconda Prompt (anaconda3) and enter the command:
```sh
conda install scrapy
conda install selenium
conda install Scrapy

```   

- All procedures related to the `Scrapy` commands of the topic [Using!](https://github.com/drbuche/InstaBot/wiki/EN_04---Using!), must be performed within this prompt.
- You can perform all InstaBot commands within this prompt.

    
### Install WebDriver

- Download the Webdriver for the browser: [Chrome](https://chromedriver.chromium.org/downloads) or [Firefox](https://github.com/mozilla/geckodriver/releases).
    
    - Make sure that the version of Webdriver is compatible with that of your browser!
    - If you have a problem with any browser, try another.
    - **I indicate the use of Firefox, as Chrome has some compatibility problems with the 'Comment' mode.** 
    - Move the Webdriver (only the driver and not the folder!) To the folder containing the module [main_bot.py](https://github.com/drbuche/InstaBot/blob/master/instabot/main_bot.py).