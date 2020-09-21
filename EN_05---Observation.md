# Observation:

- **During execution, you will have the option to select the Webdriver you want to use, in addition to selecting the browser language.**
- **Make sure you choose the language option compatible with your browser, as well as that of Webdriver**
- **The bot will display a message containing the current hashtag / profile and the date / time that started the cycle in each reference. It will also update the number of profiles / total hashtags that have already been interacted and the date / time that completed them.**
- **Like only mode: Like 1 photo every 1-2 min.**
- **Comment only mode: Comment 1 photo every 6-10min**
- **Like and Comment mode:**
    - *In hashtags mode - Like every 1-2 min and comment 1x every 10 photos.*
    - *In profile mode - Comment every 10 photos and like 3-6 photos of each profile.*
- **Trending mode Hashtags collects the top 5 of the last 24h on twitter.**
    - Repeat step 2.5 of the topic [Using!](https://github.com/drbuche/InstaBot/wiki/EN_04---Using!) whenever you want to update the list of # of the day. Otherwise, it will keep the old ones.
    - *It creates a file called [top_5_hashtags_do_dia.txt](https://github.com/drbuche/InstaBot/blob/master/instabot/top_5_hashtags_do_dia.txt), which stores the # used in the last run. This file is overwritten with each execution*
- **Use bot with common sense, as if he imitated a real person. I suggest running between 7 am until 00 am, in a period of 3-8 hours a day, leave a few days unused, etc ...**
- **The time between comments in like + comment mode is still being tested.**
- **If you have the error 'Failed to Load.' and can't upload photos and profiles, try to delete the 'geckodriver.log' file inside the instabot folder, it is automatically generated when you run the application. Also, clear your browser's cookies and make sure you don't have any other devices accessing your account at the same time through the browser.**