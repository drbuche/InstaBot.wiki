# Windows Installation Tutorial

### Requirements
- python 3 with pip
- scrapy
- selenium
- your favorite webdriver (firefox highly recommended)
- Windows 

### Setupping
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
- Download [Python](https://www.python.org/downloads/) and install. (remember to check the Path option)
   
- Update the pip at the prompt with the command:
 ```sh
-m pip install --upgrade pip

or 

pip install --upgrade pip 
```

- Install Selenium with the command:
```sh
pip install selenium
```
- Install Scrapy with the command:
```sh
pip install scrapy
```
- If you have problems installing Scrapy, you should download [Anaconda](https://www.anaconda.com/products/individual).
    - After installing, open the Anaconda Prompt (anaconda3) and enter the command:
```sh
conda install scrapy
```

   - All procedures related to the `Scrapy` commands of the topic [Using!](#using), must be performed within this prompt.
   - If you prefer, you can install selenium inside Anaconda, after that you can perform all InstaBot commands within this prompt.

```sh
conda install selenium
```   
    

- Download the Webdriver for the browser: [Chrome](https://chromedriver.chromium.org/downloads) or [Firefox](https://github.com/mozilla/geckodriver/releases).
    
    - Make sure that the version of Webdriver is compatible with that of your browser!
    - If you have a problem with any browser, try another.
    - **I indicate the use of Firefox, as Chrome has some compatibility problems with the 'Comment' mode.** 
    - Move the Webdriver (only the driver and not the folder!) To the folder containing the module [main_bot.py](https://github.com/drbuche/InstaBot/blob/master/instabot/main_bot.py).