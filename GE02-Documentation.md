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
Contributors: Zach Synder

# 2.2 - Create local git and github repository
Contributors: Aidan Meshberg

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

# 2.5 - Create HTML template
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

Contributors: Adam Smith

# 2.6 - add static files
Contributors: Zach Synder