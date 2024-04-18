TDD with Selenium: Justin Mannar
Techincal documentation for selenium testing:

first, begin with downloading the necessary libaries:
```
from django.test import TestCase, Client
from django.test import TestCase, LiveServerTestCase
from selenium import webdriver
from django.urls import reverse
from .models import *
import json
from time import *
from selenium.webdriver.common.by import By
```

Once that is done, we can begin with the actual testing. The way I understand selenium is we are doing continuous queries to get specific parts of our app so that we can add specific texts into the app.

I got 2 of the tests working, one was very simple and the other was more complex involving my forms:
```
def testModel(self):
        driver = webdriver.Chrome()

        driver.get('http://127.0.0.1:8000/')
        assert "Welcome to my data analytics app" in driver.title
 def testCharacterForm(self):
        #print('we are in tests')
        driver = webdriver.Chrome()

        driver.get('http://127.0.0.1:8000/projects/')
        sleep(4)
        create_button = driver.find_element(By.ID,'createNew')
        create_button.click()

        sleep(4)

         # Find the input fields and fill them with values
        name_input = driver.find_element(By.ID, 'id_name')
        name_input.send_keys('Justin')

        about_input = driver.find_element(By.ID, 'id_about')
        about_input.send_keys('starwars project')

        email_input = driver.find_element(By.ID, 'id_email')
        email_input.send_keys('jmannar2@uccs.edu')

    # Find and click the submit button
        submit_button = driver.find_element(By.NAME, 'Submit')
        submit_button.click()
```
With that done, the other selenium tests will follow similar formats (ateast for forms like login,logout, etc). I had alot of issues with developing this, but most came from using incorrect function calls when finding elements in my HTML source pages. Through trial and error, because I found like 4 different ways to find elements, I was able to use the "By" class in selenium and that worked perfectly when using the find_element(By.ID or By.NAME).