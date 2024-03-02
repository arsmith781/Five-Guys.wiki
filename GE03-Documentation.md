Team 1-6 Scrum GE 03 Sprint Documentation:

Title: GE02: due 2/29/24

Team name: Five Guys

Scrum Coach: Alejandro Barragan

Tech Lead: Zach Snyder

Team Members: Justin Mannar, Aidan Meshberg, Adam Smith

Scrum Synchronous Stand-Up Meeting: Wednesday 5:45-6:15pm

Asynchronous team check in schedule: Mon-Fri, expect response within 24 hours. If over weekend, expect response Mon

Agenda: 

***

Objective: Set Up Models, Database, and Admin Panel

# Version Control
Contributors: Aidan<br>
Let's not lie, this is very easy. First; go to your main branch on whatever you use for command line (git bash, windows PowerShell, etc.), make sure it says "main" and not "master" to ensure you're in the right place. Second, run the command 
```html
git branch GE03
```
where GE03 is what the new branch will be called, you can call it whatever so long as you know what it is. Third, to switch to this branch, run the command 
```html
git checkout GE03 
```
After you've made changes and you're ready to merge, use 
```html
git checkout main
``` 
to go back to main, then use 
```html
git merge GE03
```
 to merge your branch into main, you can use 
```html
git add
``` 
for conflicting files, which no one here should have, and then finalize the merge with 
```html
git commit
``` 
To actually do the merge you do 
```html
git push origin main
``` 
and let it update files. At this point, it's not too hard as we've done it already, and also that it's 5 commands in total, git; branch, checkout, merge, commit, and push origin

# Set Up Database and Migrations
Contributors: Zach
This program will be done using Django's default SQLite Database.

You will need some way of viewing the database. This documentation used the "SQLite Viewer" extension in Visual Studio Code.

Activate the virtual environment that currently holds your project. Navigate to GE02 Documentation on the right side of this page for more information about this step.

Run the command 
```html
python manage.py migrate
``` 

You can check that you successfully set up and migrated the database by running the command 

```html
python manage.py runserver
``` 

And ensuring there are no warnings about unapplied migrations when the server is started.

# Create SuperUser and Login to Admin Panel
Contributors: Alejandro<br>
When trying to navigate to the admin panel of the website, it will prompt you to enter a username and password. We do not have that yet so lets create a superuser. In your command prompt, type in:
```html
py manage.py createsuperuser
```
You will be prompted to enter a username, email, and a strong password. Now restart the server by typing in:
```html
py manage.py runserver
```
Access the admin panel with the URL: http://127.0.0.1:8000/admin/
![image](https://github.com/arsmith781/Five-Guys/assets/112032458/305e3182-fee8-408d-bb36-28b4b3920cb4)

You will enter the credentials you created when you ran the createsuperuser command.


# Create Student Model
Contributors: Adam

In `portfolio_app/models.py` add/paste the following code for a Student model. 

```python
class Student(models.Model):

    # List of choices for major value in database, human readable name
    MAJOR = (
        ('CSCI-BS', 'BS in Computer Science'),
        ('CPEN-BS', 'BS in Computer Engineering'),
        ('BIGD-BI', 'BI in Game Design and Development'),
        ('BICS-BI', 'BI in Computer Science'),
        ('BISC-BI', 'BI in Computer Security'),
        ('CSCI-BA', 'BA in Computer Science'),
        ('DASE-BS', 'BS in Data Analytics and Systems Engineering')
        )
    name = models.CharField(max_length=200)
    email = models.CharField("UCCS Email", max_length=200)
    major = models.CharField(max_length=200, choices=MAJOR, blank=True)
```

This will add a "Student" model template for the database to access. For this access to happen you need to do some migration via the following commands

```
python manage.py makemigrations
python manage.py migrate
```

The first command will prep the database for migrations to occur while the second command will add the migration to the database. 

In order for the new model to be seen on the database you must first "register" the model with `portfolio_app/admin.py` this is done via the following code.

```python 
from django.contrib import admin
from .models import Student, Project, Portfolio

# Register your models here.
admin.site.register(Student)
```
Now the admin site will be able to find the Student table in the database as per the following screenshot.

<img width="340" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/6817c1d4-0f53-4dca-a55f-15b9e23f6fd8">

When you try to add a student the "major" field will not be required. This is due to the `blank=True` parameter within the major variable. To make the major required simply delete this as the default for blank is False. After doing so attempting to add a student with blank fields will result in the following. 

<img width="468" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/6643b647-888d-4f49-a6ce-52c37a901572">

Currently when viewing the student database individual students appear as `Student object (1)`. This is not that informative to view so let's change that. To do so override the __str__ method in the Student class in models.py. Add the following method to view students by name.

```python
    def __str__(self):
        return self.name
```

After doing so the database now appears as 

<img width="468" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/02c55b48-ebfd-4723-bcbb-b8023a35b301">

In the future, we need to be able to reference where a specific student is inside a database (resource path). To add this functionality add the get_abolute_url() method to the student. This method also needs the following library

```python
from django.urls import reverse
```

And then add this method
```python
    def get_absolute_url(self):
        return reverse('portfolio-detail', args=[str(self.id)])
```

This function reverses the URL of an individual student object (via its database ID) and then returns it. It also adds the `View On Site` button to the server (currently does nothing). This button looks like this. 

<img width="468" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/2f3e5430-7c5b-4ef0-9285-568618d4b4e5">


# Update Student Model
Contributors: Justin

Now that you have your student model working, it is time to update it with some other models and relationships between them! First, you will need to enter models.py and create a model for "portfolio" and a model for "Project". I found that, later when we are doing relationships, it is necessary to have the "Portfolio" model first and above the other 2 so that they can use Portfolio in them. Once you are ready, your "Portfolio" model could look like:

```
class Portfolio(models.Model):
    title = models.CharField(max_length=200)
    email = models.CharField(max_length=200)
    is_Active = models.BooleanField(default = False)
    about = models.CharField(max_length=200, null=True, blank = True)

    def __str__(self):
        return self.title
    
    def get_absolute_url(self):
        return reverse('student-detail', args=[str(self.id)])
```

And your "Project" model could look like:
```
class Project(models.Model):
    title = models.CharField(max_length=200, null = True)
    description = models.CharField(max_length=200, null = True,)
    portfolio = models.ForeignKey(Portfolio, null = True, on_delete = models.CASCADE)
    #one to many foreign key call goes here relating Portfolio and Project class

    def __str__(self):
        return self.title
    
    def get_absolute_url(self):
        return reverse('student-detail', args=[str(self.id)])
```

Once you have these models done, make sure to migrate your changes to the portfolio app and/or your server. In order to do this, do the following commands in command line:

Also, be sure that your admin.py file has each model imported and registered so that the migrations go through smoothly. Once you have everything imported/registered, your admin.py should look something like this:
```
from django.contrib import admin
from .models import Student
from .models import Project
from .models import Portfolio

# Register your models here.

admin.site.register(Student)
admin.site.register(Project)
admin.site.register(Portfolio)
```
Now we can run the following commands to make the migrations. 

```
python manage.py makemigrations
```
This will make it so that any migration edits you have at the moment are ready to migrate

```
python manage.py migrate
```
This will actually migrate your changes 
```

From there, start your server and be sure to got to ```http://127.0.0.1:8000/admin``` (pretty sure it is the exact same line for everyone but if not just do the same URL you usually use to access your server). 

Once your changes are migrated, you are good to go!

 