## How to Run the smoke tests
$ `docker-compose -f docker-compose-with-californica.yml run web bundle exec rspec --tag smoketest spec/smoketests`

---

#### If you get the error:
```
Selenium::WebDriver::Error::UnknownError:
            unknown error: Chrome failed to start: exited abnormally
              (unknown error: DevToolsActivePort file doesn't exist)
              (The process started from chrome location /usr/bin/chromium is no longer running, so ChromeDriver is assuming that Chrome has crashed.)
              (Driver info: chromedriver=73.0.3683.75,platform=Linux 4.9.125-linuxkit x86_64)
```
#### Run this and then run the tests again  
$ `docker-compose -f docker-compose-with-californica.yml run web apt-get install chromium chromedriver -y`