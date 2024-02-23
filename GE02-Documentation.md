Team 1-6 Scrum GE 02 Sprint Documentation:

Title: GE02: due 2/17/24

Team name: Five Guys

Scrum Coach: Justin Mannar

Tech Lead: Adam Smith

Team Members: Zach Snyder, Alejandro Barragan, Aidan Meshberg

Scrum Synchronous Stand-Up Meeting: Wednesday 5:45-7:00pm

Asynchronous team check in schedule: Mon-Fri, expect response within 24 hours. If over weekend, expect response Mon

Agenda: 

***
# 2.1 - Create Virtual Environment and Django project
Contributors: Zach Snyder

**Documentation provided in this section is based off Python 3.11.4 on a system running Windows 11, using command prompt as the terminal.**  

First, ensure you have the correct version of python installed. This can be done by visiting python.org, going to the downloads tab, and finding the appropriate Python version and installer for your operating system. Download, run, and complete the setup.

To ensure the system is using the desired version of Python, type the command:
```html
python --version
```
This will display the current running version of python so you can ensure the correct version was installed, and no newer version is present and taking priority.

Using the following commands, create a directory which will store the virtual environment:
```html
mkdir <directory name> #this will create a subdirectory with the name specified in the current working directory

cd <directory name> #this will change the current working directory to the specified directory. The argument can also be a directory path.
```

The directory name I chose was "Portfolio". This name can be any name. Using the Portfolio directory name, the commands for this step would be:
```html
mkdir Portfolio
cd Portfolio
```

Now Create the virtual environment. Creating a virtual environment with Python is a built in feature for version 3+. The command to create the virtual environment is:
```html
python -m venv <environment name>
```
I used the name djvenv for Django virtual environment. The command was:
```html
python -m venv djvenv
```

In that directory is a file that will activate the virtual environment in the current terminal. From the current working (Portfolio) directory, in djvenv\Scripts there are activation script(s) based on the operating system being used. For windows, there is a script for powershell and a script for command prompt. Activate using the correct command for the terminal being used:
```html
djvenv\Scripts\activate.bat #command prompt
djvenv\Scripts\Activate.ps1 #PowerShell
```
*Note: if the virtual environment was named something else, substitute that in for djvenv

The next step is to install Django into this virtual environment. This tutorial uses version 4.2, leave out the "==version#" argument to install the latest version of Django. Run the command:
```html
pip install Django==4.2
```
You may be prompted to upgrade pip. The terminal will print the command to use to upgrade pip if it is available. The command in my case was:
```html
python.exe -m pip install --upgrade pip
```

Start the Django project. This is done by running this command in the activated virtual environment terminal:
```html
django-admin startproject django_project
```

This makes a subdirectory in portfolio called django_project, which is not necessary. To clean this up and avoid messy nested subdirectories, the contents of django_project can be moved into the parent directory(Portfolio if following this documentation), and the django_project directory automatically created can now be removed. 

**This step is optional, however this documentation performed this step, so in order to follow commands for the rest of this section the user will have to find and specify the file path relative to the working directory. If this step is skipped, everything will still work, however the commands in this documentation will not work without modification.

Start the Django server. This is straightforward if everything else is working to this point, use the command:
```html
python manage.py runserver
```
If the working directory was not altered as specified above, replace manage.py with the filepath to manage.py.
The server should now be running.

To check if the server is running, in a web browser try to load localhost:8000
The page will load to a Django success splash screen if everything was successful to this point.

Now we are going to create a file of what is installed. The current terminal will no longer allow you to interact with it by typing while the server is running. It is essentially a log for server information now. 

Open a new terminal window, and change directory back to the portfolio(or the name of your virtual environment) directory that the virtual environment is stored in it. Again call the activation script as done previously in this tutorial, so this new terminal window is now an active command line interface with the virtual environment. 

Run the following command to create a txt file of the installed services in the working directory:
```html
pip freeze > requirements.txt
```

This will create a txt file that can be viewed from the Portfolio directory. Mine looked like this:
```html
asgiref==3.7.2
Django==4.2
sqlparse==0.4.4
tzdata==2024.1
```

The last step of this section is to set up the environment to be worked on within Visual Studio Code. For this step, all that is required is to open a new window of VS code, click on "Open Folder...", and navigate to the directory where the virtual environment is stored(Portfolio Directory if following this documentation.


# 2.2 - Create local git and github repository
Contributors: Aidan Meshberg

Repository setup

First thing, go to your preferred version of GitHub, and make a new repository.
Call it whatever you want, and
initialize the repository.
Add a file to the repository (read me normally) so you can make sure it has something in there,
comit the read me.
Make a folder on your desktop to link repository to, then
go to cmd and cd into that folder and then
do "git init" when cd'ed into the folder.
After do "git remote add origin URL" where the url is the repository URL
you can add a test file to test commit to make sure it was done correctly

Git ignore
There are two ways to do a gitignore. One is to have github make the default gitignore for whatever language you want (Python for us). The other is to
go to cmd, where the linked repostory is.
Then "touch .gitignore", and
add whatever you want to ignore into the file
then commit it to main




# 2.3 - Create portfolio app
Contributors: Alejandro Barragan

Activate your virtual environment using the py manage.py runserver command.

Go into the django-portfolio directory and run the this command:
django-admin startapp portfolio_app
This will create a Django app inside your portfolio directory. I ran into an issue where the portfolio_app was being created inside the django-portfolio directory. I simply deleted the portfolio_app folder inside the django-portfolio directory and ran the command and it worked.

Inside of the django_project `settings.py file`, make sure the contents of the file look like this:
```html
INSTALLED_APPS = [
# ...
   'django.contrib.auth',
   'django.contrib.contenttypes',
   'django.contrib.sessions',
   'django.contrib.messages',
   'Django.contrib.staticfiles',
   # Add your app name here
   'portfolio_app', 
]
# Add support for authenticating users
AUTHENTICATION_BACKENDS = [
   'django.contrib.auth.backends.ModelBackend',
]
```

# 2.4 - Define URL path and view
Contributors: Justin Mannar

Inside of your IDE (VS code in my case), navigate to your Django_project urls.py file and copy paste the following code into the file:

```html
from django.contrib import admin
from django.urls import path, include
urlpatterns = [
path('admin/', admin.site.urls),
#connect path to portfolio_app urls
path('', include('portfolio_app.urls')),
]
```
I am pretty sure my file looked almost like this before I copied and pasted, but just to be sure the full code is supplied. 

Next, adjust your portfolio_app/views.py file so that it looks like the following:
```html
from django.shortcuts import render
from django.http import HttpResponse
# Create your views here.
def index(request):

# Render the HTML template index.html with the data in the context variable.
   return HttpResponse('home page')
```

Once this is done, create a urls.py file, located in your portfolio_app folder, and write the following code inside:
```html
from django.urls import path
from . import views

urlpatterns = [
#path function defines a url pattern
#'' is empty to represent based path to app
# views.index is the function defined in views.py
# name='index' parameter is to dynamically create url
# example in html <a href="{% url 'index' %}">Home</a>.
path('', views.index, name='index'),
]
```
At this point, you are ready to start the virtual environment up; run this command:
```html
python manage.py runserver
```
I was on windows, so this command did not work for me. I had to go into my djvenv folder through command line, and then run the command:
```html
.\Scripts\Activate.ps1
```
Assuming everything has worked correctly and the environment is running, you can start the server. type the following into the search bar on google (or some engine):
```html
http://127.0.0.1:8000/
```

when you go to the directed page, you should see a blank screen with "home page" in the upper left corner. 
If you see that, congrats you're almost there!

The next step is to go back to your IDE and edit the portfolio_app/views.py with the following code:
```html
from django.shortcuts import render
from django.http import HttpResponse
# Create your views here.
def index(request):
# Render index.html
return render( request, 'portfolio_app/index.html')
```

Now reopen your server by typing in the code from above (http://127.0.0.1:8000/) and you should see a new page with some errors. We will fix fix that error in the next section. 

Now be sure to version your code by pushing your changes to sprint01 on github, and you are done with this section. 

# 2.5 - Create HTML template

Contributors: Adam Smith

Navigate to your portfolio_app folder and create a folder called `templates`. 

Inside this `templates` folder create another folder called `portfolio_app`. 

Inside the `portfolio_app` folder (the one inside templates) create a `base_template.html` and `index.html` file. Your file structure should be similar to the following

<img width="229" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/e3a89318-b062-45cf-a8c3-70bed639a205">

Paste the following into `base_template.html`
```html
{% load static %}

<!DOCTYPE html>
<html lang="en">
 <head>
   <title>UCCS CS Students</title>
   <meta charset="utf-8">
   <meta name="viewport" content="width=device-width, initial-scale=1">
   <title>Bootstrap demo</title>
   <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.1/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-4bw+/aepP/YC94hEpVNVgiZdgIC5+VKNBQNGCHeKRQN+PtmoHDEXuppvnDJzQIu9" crossorigin="anonymous">
 </head>

 <body>
   <div class="container-fluid">

     <!-- Navbar-->
     <nav class="navbar navbar-expand-lg bg-body-tertiary">
       <img src="{% static 'images/uccs_logo.gif' %}">
       <div class="container-fluid">
         <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNavAltMarkup" aria-controls="navbarNavAltMarkup" aria-expanded="false" aria-label="Toggle navigation">
           <span class="navbar-toggler-icon"></span>
         </button>
         <div class="collapse navbar-collapse" id="navbarNavAltMarkup">
           <div class="navbar-nav">
             <!--  {% url 'index' %}  is defined in url path to dynamically create url -->
             <a class="nav-link active" aria-current="page" href="{% url 'index' %}">Home</a>
             <a class="nav-link" href="#">Menu 2</a>
             <a class="nav-link" href="#">Menu 3</a>
             {% if user.is_authenticated %}
               <a class="nav-link" href="{% url 'logout' %}?next={{ request.path }}">Logout {{user}}</a>
             {% else %}
               <a class="nav-link" href="{% url 'login' %}?next={{ request.path }}">Login</a>
             {% endif %}
           </div>
         </div>
       </div>
     </nav>

       <div class="col-sm-10">
         <!-- add block content from html template -->
         {% block content %}
         {% endblock %}
       </div>
     </div>
   </div>
 </body>
</html>
```

In addition to the instruction you must modify `portfolio/django_project/urls.py`

You must add `from django.contrib.auth import views as auth_views` in the import and `path('login/', auth_views.LoginView.as_view(), name='login'),` to the url patterns.

in total it should look like this
```python
"""
URL configuration for django_project project.

The `urlpatterns` list routes URLs to views. For more information please see:
    https://docs.djangoproject.com/en/5.0/topics/http/urls/
Examples:
Function views
    1. Add an import:  from my_app import views
    2. Add a URL to urlpatterns:  path('', views.home, name='home')
Class-based views
    1. Add an import:  from other_app.views import Home
    2. Add a URL to urlpatterns:  path('', Home.as_view(), name='home')
Including another URLconf
    1. Import the include() function: from django.urls import include, path
    2. Add a URL to urlpatterns:  path('blog/', include('blog.urls'))
"""
from django.contrib import admin
from django.urls import path, include
from django.contrib.auth import views as auth_views


urlpatterns = [
    path("admin/", admin.site.urls),
    path('', include('portfolio_app.urls')),
    path('login/', auth_views.LoginView.as_view(), name='login'),
]

```


Without adding the indicted lines above my server produced this output
![image](https://github.com/arsmith781/Five-Guys/assets/92188553/45059e29-2998-47e6-9c34-d8b52319509d)

Next paste the following into `index.html`
```html
<!-- inherit from base.html-->
{% extends "portfolio_app/base_template.html" %}

<!-- Replace block content in base_template.html -->
{% block content %}
<h1>Computer Science Portfolios</h1>

<h2>More to come from Name!</h2>

{% endblock %}
```
Now run your server via: `python manage.py runserver`

If the correct lines were added in `urls.py` the server should look like the following
<img width="524" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/0af387d3-f1b0-4dd2-bdbd-3a39347e2894">

> [!NOTE]
> In the assignment a different screenshot is given. This is due to the given base_template.html having code to be implemented in section 2.6

To version on the `sprint01` branch use the following git commands
```
git checkout sprint01
git add .
git commit -m "2.5 complete!"
```
If desired push to the branch via
```
git push --set-upstream origin sprint01
```

# 2.6 - Add Static Files
Contributors: Zach Snyder

The last step we are going to do is add a static file(an image) to be displayed on the website.

First we need to create a directory to store them. Create a directory inside of the portfolio_app directory named `static`. Then create a directory inside of the static directory named `images`. Inside of that directory we are going to place our image. To follow this tutorial, use the following image:

[image download](https://brand.uccs.edu/sites/g/files/kjihxj1416/files/inline-images/uccs-signature-email.gif)

Now we need to update the settings file inside `django_project` so the static files can be located.

At the top of the settings file, add the line `import os`

That line of code should be added above the line that says `from pathlib import Path`

Next scroll down to the line of code in settings.py that says `STATIC_URL = 'static/'`

Add these lines of code below that line:
```html
STATICFILES_DIRS = [
os.path.join(BASE_DIR, 'static')
]

MEDIA_URL = '/images/'
```

The first few lines of settings.py should now look like this:
![image](https://github.com/arsmith781/Five-Guys/assets/98509437/dd55bdd1-4593-42b6-bafa-dbfb42f95c51)

And the last few should look like this:
![image](https://github.com/arsmith781/Five-Guys/assets/98509437/6f24f93f-5813-472f-a169-e860a6352d46)

**Note: These next steps will explain how to edit the base template file to display the picture at the top of the website, however if you copied the code from section 2.5 that code is already included in the base template file.**

Open the `base_template.html` file located in the `templates\portfolio_app` directory.

Make sure to put the line of code `{% load static %}` at the top of the file.

If there is a line `<a class="navbar-brand" href="#">Navbar</a>` in the navbar part of your code, replace it with the following:
```html
 <img src="{% static 'images/uccs_logo.gif' %}">
```

The image should now be up and visible on the website! Make sure the server is running (use `python manage.py runserver` in your terminal that is activated in your virtual environment if it is not), and navigate to the following address in a web browser: [ http://127.0.0.1:8000]( http://127.0.0.1:8000)

You should be able to see the website with the text from before and now with the logo we have added. Mine looked like this:
![image](https://github.com/arsmith781/Five-Guys/assets/98509437/5d29c998-4f27-497c-9502-8f3f7529e3d7)

All that is left to do is version the code.

Make sure you are in the sprint01 branch by running `git checkout sprint01`

Use `git status` to look at the files that were changed that are not currently being tracked

Use `git add [file name]` to add the files you want to commit. 

Use `git commit -m "name"` to label and commit your changes

Run `git push origin sprint01` to push these changes to the remote repository.

Switch back to the main branch, run `git checkout main`

Merge the changes from sprint01 using `git merge sprint01`

*Note! I ran into trouble here. I had two files that were binary files git could not merge. This was because I forgot to include the path where these files were located in my `python.gitignore` file. I used `git rm --cached [file path]` to remove these files from the tracked files list. 

Another issue I ran into was trying to merge with uncommited changes on main. Simply run `git commit` if you receive this error.

We wanted to tag this version as GE02, so do that using the command `git tag GE02`

Now all we have to do is push the updated main branch to the remote repository. Run `git push origin main` 

You have now pushed your working django website files into the remote repository tagged GE02. Congratulations if you were able to get everything up and working!

***

# Retrospective
What went well

1. Communication was good
2. Documentation was thorough and easy to follow
3. Debugging was fast and helped out

What to improve

1. Pinging on discord for when to meet

We will commit to pinging people when meeting times/places are decided or if they have a question for a group. 




