WIP  
To run the **dev profile** Cucumber tests locally you need:  
**Geckodriver 0.18.0** in your PATH from https://github.com/mozilla/geckodriver/releases  
**Firefox 54.0** or greater  

To run the **oauth profile** Cucumber tests locally you additionally need:  
**TMC_APP_ID** and **TMC_SECRET** set to the proper values in your gradle.properties or as environment variables.

If geckodriver can't find Firefox, try setting `webdriver.firefox.bin` to the location of your Firefox bin in your gradle.properties. More info at https://github.com/SeleniumHQ/selenium/wiki/FirefoxDriver

As an alternative you can try using ChromeDriver by changing the line `driver = new FirefoxDriver();` to `driver = new ChromeDriver();`. See further instructions at https://sites.google.com/a/chromium.org/chromedriver/home