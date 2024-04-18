# TDD with Selenium: Justin Mannar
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

***

# Role Based Authentication: Adam Smith

By Adam Smith

For role-based authentication "L20 User Authentication and Permissions" was very helpful. The steps described in this document follow the steps explained in this lecture. Here's a download link.
[L20 User Authentication.pdf](https://github.com/arsmith781/QRC-Work-Requests/files/14968065/L20.User.Authentication.pdf)

## Settings.py changes
The first step was to add some information to the settings.py file. You must add the path to the templates folder so django can find some new templates we'll add later. You must also add a URL path to go to once a user is logged in.

Code to add to settings.py
```python 
import os
TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        "DIRS": [os.path.join(BASE_DIR, 'templates')],
```
At the bottom
```python 
LOGIN_REDIRECT_URL = '/'
```

## HTML Templates
HTML templates can downloaded from the following link
[registration.zip](https://drive.google.com/file/d/1j7FYnCWSvRDA1LZUnYrEHfQeCB56jCVx/view)
 place the downloaded folder into your apps "templates" folder. The folder structure is shown below

<img width="314" alt="image" src="https://github.com/arsmith781/QRC-Work-Requests/assets/92188553/66a535d1-dd30-40af-b801-5bd95aa87138">

In order to use these templates a new URL path needs to be added in the urls.py file.
```python
urlpatterns = [
    # some other paths
    path('accounts/', include('django.contrib.auth.urls')),  # this will include the login, logout, password_change_(reset/done)
]
```

Before we can use the link to go to all the webpages the templates we downloaded need to change. As of now each template contains a base template for portfolio_app. Since our base template is named something else this should changed to your apps name. 

Once that is done comment out the following line in the login.html, this line is for connecting a view function we don't have yet and will throw an error if its not commented out. 
```html
   {# <p><a href="{% url 'register_page' %}">Register</a></p> #}
```

One this is commented out you can start the server and go to [http://127.0.0.1:8000/accounts/login/](http://127.0.0.1:8000/accounts/login/) and try to login with your superuser account that is used in the admin panel. 

## Register a new user
To register a new user a new user group needs to created in the admin panel. 

Once this is done a user attribute can be added to any model. This class will extend django default "User" class which has several attributes associated with it. [Django documentation here](https://docs.djangoproject.com/en/5.0/ref/contrib/auth/)

To add a user to a model the following code can be used
```python 
from django.contrib.auth.models import User

user = models.OneToOneField(User, null=True, on_delete=models.CASCADE)
```

Now that we have a user we can create the form for making a user. In forms.py add the following code. In my case I wanted a first name and last name in addition to a username. As such I added those fields. 
```python 
from django.contrib.auth.forms import UserCreationForm
from django.contrib.auth.models import User

class CreateUserForm(UserCreationForm):
    class Meta:
        model = User
        fields = ['first_name', 'last_name', 'username', 'email', 'password1', 'password2']
```

Finally we can start making a view function for registering. First add the following path to urlPatterns in urls.py
```python 
    path('accounts/register', views.registerPage, name='register_page'),
```

Then add we can make a new function in views.py for registering. The function is most likely not copy and pasteable as I use a model relevant to my app. The baseline code is usable. 

```python 
from .forms import *
from django.contrib.auth.models import Group
from django.contrib import messages

def registerPage(request):
    form = CreateUserForm()

    if request.method == 'POST':
        form = CreateUserForm(request.POST)
        if form.is_valid():
            user = form.save()  # get user information

            group = Group.objects.get(name='Staff_role') # default to a role created in the admin panel (rental group html to come)
            # get some data about the user
            username = form.cleaned_data.get('username')
            firstName = form.cleaned_data.get('first_name')
            lastName = form.cleaned_data.get('last_name')
            # add the user to the group
            user.groups.add(group)
            # create a new staff memeber account (html for rental group or staff to come later
            staff = StaffAccount.objects.create(user=user,)
            
            # set the variables in the model
            staff.name = f'{firstName.capitalize()} {lastName.capitalize()}'
            staff.is_staff = True
            staff.is_admin = False
            staff.is_rental_group = False
            staff.save()
            
            # display  a message and send to login page
            messages.success(request, f'Account was created for {username}')
            return redirect('login')

    context = {'form': form}
    return render(request, 'registration/register.html', context)
```
Then uncomment the line we did earlier
```html
   <p><a href="{% url 'register_page' %}">Register</a></p>
```
Now a user should be able to register and be redirected to the login page post-registration. A new user should appear in the Admin panel as well. The hot link to register a user is [http://127.0.0.1:8000/accounts/register](http://127.0.0.1:8000/accounts/register)

For now this is all I need for my app. If desired the slides can be followed for a page to show the user information so that they can change it. 

## Having view functions require a logged-in user.
Now that the user can log in we should hide some of the website functionality from users that are not logged in. To do so we will use a Django mixin for our class based list and detail views. The code for this is below
```python 
from django.contrib.auth.mixins import LoginRequiredMixin
class WorkRequestListView(LoginRequiredMixin, generic.ListView):
    model = WorkRequest


class WorkRequestDetailView(LoginRequiredMixin, generic.DetailView):
    model = WorkRequest
```

To add log-in required to our custom view functions we need to a decorator. A good video guide (starts at about 10:30) is [User Role Based Permissions & Authentication | Django (3.0) Crash Course Tutorials (pt 15)](https://www.youtube.com/watch?v=eBsc65jTKvw&list=PL-51WBLyFTg2vW-_6XBoUpE7vpmoR3ztO&index=16).

First create a new `decorators.py` file in your app (save level as forms.py and models.py). Inside of this file create the following decorator
```python
from django.http import HttpResponse
from django.shortcuts import redirect


## Decorator for views function requiring a login
def allowed_users(allowed_roles=[]):
    # pass in the function we're wrapping
    def decorator(view_func):
        def wrapper_func(request, *args, **kwargs):
            # debug statement
            print('Role(s)', allowed_roles)
            group = None
            if request.user.groups.exists():
                group = request.user.groups.all()[0].name
            if group in allowed_roles:
                return view_func(request, *args, **kwargs)
            else:
                return HttpResponse("You can't view this page")
        return wrapper_func
    return decorator
```

This decorator can be placed before any function and take the roles we want to be allowed to use that function (if more than one was created in the admin panel). 

This in combination with a django decorator `login_required` can allows us to give certain roles certain actions. First import the following libraries into views.py
```python
from django.contrib.auth.decorators import login_required
from.decorators import allowed_users
```

Then you can add decorators before any function (not class). The two to add are below with an example
```python
@login_required(login_url='login')
@allowed_users(allowed_roles=['exmaple1_role', 'exmaple1_role'])
def createWorkRequests(request):
    # some code
```

The roles in the allow_users _**must match**_ the names of the groups added to the admin panel. Now we can logout via [http://127.0.0.1:8000/accounts/logout/](http://127.0.0.1:8000/accounts/logout/) and go to the the view functions URL we added decorators to. If we are not logged in we should be redirected to do so. If we are logged in and not an allowed role the website should bring up a _super basic_ HTML saying so (white screen with text). 

<br>
# Attribute (object) based permissions: Aidan Meshberg
<br>
Overview:
With attribute based, it's like how we set up the portfolio app but it gets much more involved. The attributes can be anything from where you're accessing something, what time it is, or even as simple as department (which is what we did). In many UCCS cybersecurity classes we go over what it means to have a "secure" connection, and many industry places will use time and point of access to make sure that their system is secure. For example, no one can log into a server off of working hours and lunch, so if someone is trying to access it during those hours the connection is immediately shut down, the audit (log of everything that happens in a server) is updated, and some system admin would be immediately notified. For the portfolio app, any student (department) would be aloud to make a portfolio and all things attached to that, any companies wouldn't be aloud to do that, as they aren't in the department students are.

How to implement, depending on what you want, you just have to set parameters that coincide with what you want. Want people to be off from 11:30am-12:30pm and 8pm-8am? Then set a time module to say that it's inaccessible during that time. Want some users to do something while others can't? Just lock out what you don't want people to do. It's all dependent on what you need with attribute based

Django example:
```
from django.db import models

class aModel(models.Model):
    #whatever this model has

    class Meta:
        permissions = [
            ("can_edit_feature", "Can edit this feature"),
            ("can_delete_instance", "Can delete this instance"),
            #List keeps going as needed
        ]
```

in addition to this, the 
```
has_perm()
```
function checks if a model (class) can do something, if they have permission, they can, if not, they can't.
Time and location are much more involved, so I won't mention them in detail.
For time you have to set up starting, end, and the permission time. Then you need to check what time it is and confirm or deny based on that. The entire process is a bit lengthy code wise. Location based permission is even more involved, as you have to geo check where people are.
