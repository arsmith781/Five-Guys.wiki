
# Bootstrap 5 for Mac
Contributors: Adam Smith

Activate the venv for your project and run
```
python -m pip install django-bootstrap5
```

The -m will install bootstrap in the correct module library for your project. Now we need to tell django that we have bootstrap installed. 

We need to change `setting.py -> INSTALLED_APPS` to be as follows. Then adds the following line. 
```
'django_bootstrap5',
```

<img width="299" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/337f5358-171e-44a3-8cfd-f114fd755126">

To test bootstrap installation we need to add the following lines to `base_template.html` at the top add this code
```html
{% load django_bootstrap5 %}
```

and after the first `<head>` add this code

```html
   {% bootstrap_css %}
   {% bootstrap_javascript %}
   {% bootstrap_messages %}
```

Now when we run our server no errors should show.

If you get the following error:

<img width="640" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/b72073c8-498d-4aaa-a7a3-2a859b837f84">

Make sure bootstrap was installed in `djvenv` and it's `django_bootstrap5` in settings. NOTE: the error may say dash but do underscore


# Bootstrap 5 for windows
Contributors: Zach Snyder

No extra documentation, the process is exactly the same as it is for MAC as we are now working in the virtual environment.

# Display home page of active portfolios, Display portfolio details, Display project list
Contributors: Justin Mannar

                (Display home page of active portfolios)

Before you start this section and anything after, make sure you make migrations. I thought I had, but I was wrong and it took me a long time get it all working. In hindsight, it was probably working a while before, but not having the migrations were messing it up.

Remember that the commands for that are : 
```
python manage.py makemigrations
```

followed by : 
```
python manage.py migrate
```

Once you have done this, or you are sure that you migrated since your last changes, continue onto the next steps

add code to your views.py so that it looks like this:
```
from django.shortcuts import render
from django.http import HttpResponse
from .models import *

# Create your views here.
def index(request):

# Render the HTML template index.html with the data in the context variable.
    studentActivePortfolios = Student.objects.select_related('portfolio').all().filter(portfolio__is_Active=True)
    print("Active portfolio query set:", studentActivePortfolios)
    return render(request, 'portfolio_app/index.html', {'studentActivePortfolios': studentActivePortfolios})
  # return render( request, 'portfolio_app/index.html')
```

If you want to create a new view (I made one for my portfolios but ended up not using it), do the following in your urls.py
```
from django.urls import path
from . import views

urlpatterns = [
#path function defines a url pattern
#'' is empty to represent based path to app
# views.index is the function defined in views.py
# name='index' parameter is to dynamically create url
# example in html <a href="{% url 'index' %}">Home</a>.
    path('', views.index, name='index'),
    path('testing', views.Portfolio, name = 'portfolio'),
]
```

At this point, you can edit your index.html file to look like this:
```
<!-- inherit from base.html-->
{% extends "portfolio_app/base_template.html" %}

<!-- Replace block content in base_template.html -->
{% block content %}
<h1>Computer Science Portfolios</h1>

<h2>More to come from Justin!</h2>

    <ul class="list-group">
        {% for i in studentActivePortfolios %} 
            <li class="list-group-item">Name: {{ i.name }} 
                <p><strong>Portfolio:{{ i.portfolio.title }} 
              
                </strong></p> 
            </li> 
        {% endfor %} 
    </ul>  
{% endblock %}
```
Once this is done, save your code and refresh your server, and you should see the students with an active portfolio

Display portfolio details:

In order to display the portfolio details, I altered my student_detail.html to look like the following:
```
<li>Portfolio Active: {{ student.portfolio.is_Active }}</li>
    <li>Contact Email: {{ student.portfolio.email }}</li>
    <li>Description: {{ student.portfolio.about }}</li>
    
<h2>Projects</h2>
<div class="blue-box">
    <a class="btn btn-info" href="{% url 'create_Project' %}" role="button">Create new</a>
    </div>
    {% for project in student.portfolio.project_set.all %}
        <li>{{ project.title }}
            <div class="blue-box">
            <a class="btn btn-info" href="{{ project.get_absolute_url }}" role="button">View</a>
            </div>
            <div class="yellow-box">
            <a class="btn btn-sm btn-info" href="{% url 'update_Project' project.id %}" role="button">Update</a>
            </div>
            <div class="red-box">
            <a class="btn btn-danger btn-sm " href="{% url 'delete_Project' project.id %}" role="button">Delete</a>
            </div>
            <p></p>
        </li>
    {% endfor  %}
</ul>
```
I also used these 5 urls to link the buttons to their respective links:
```
path('create_Project/', views.add_project, name='create_Project'),
    path('update_Project/<str:pk>/', views.update_project, name= 'update_Project'),
    path('delete_Project/<str:pk>/', views.delete_project, name= 'delete_Project'),
    path('view_Portfolio/',views.view_portfolio, name='view_Portfolio'),
    path('update_Portfolio/<int:pk>/',views.update_Portfolio,name='update_Portfolio')
```
Once you change those to your links, respectively, you should be able to see the portfolio details

Displaying project list:

in order to display the active projects, I altered my project_list.py file to look like the following:
```
{% extends 'portfolio_app/base_template.html' %}

{% block content %}
    <h1>Project List</h1>
    {% if project_list %}
        <ul>
            {% for project in project_list %}
                <li>
                    <a href = "{{ project.get_absolute_url }}">{{project.title }}</a>
                </li>
            {% endfor %}
        </ul>
    {% else %}
        <p>There are no projects registered.</p>
    {% endif %}
{% endblock %}
``` 

# Display project detail, Display student list, Display Student details
Contributors: Alejandro Barragan

Display project detail:

In order to display the project details inside of the portfolio, we need to create a certain view. Inside the views.py file, make sure to have this line of code in there:
```html
class ProjectListView(generic.ListView):
    model = Project
```

After that we need to create a HTML template called portfolio_detail.html. Inside of that file, the following code should be inserted:
```html
{% extends 'portfolio_app/base_template.html' %}

{% block content %}
<h1> Projects </h1>
{% if project_list %}
<ul>
    {% for project in project_list %}
    <li>
        <a href="{% url 'project-detail' project.pk %}">{{ project.title }}</a>
    </li>

    {% endfor %}
</ul>
{% else %}
<p> There are no projects registered. </p>
{% endif %}
{% endblock %}
```

After that, add the following line of code to your urls.py file:
```
    path('projects/', views.ProjectListView.as_view(), name='project'),
```

We need to modify our urls.py and views.py file. First update the views.py file to include the following:
```
class StudentListView(generic.ListView):
    model = Student

class StudentDetailView(generic.DetailView):
    model = Student
```

Display Student List:
Now we need to make an html template to display all registered students. Inside the templates folder in portfolio_app, create a new HTML file called student_list.html. Inside of that file, it should have the following code:
```HTML
{% extends 'portfolio_app/base_template.html' %}

{% block content %}
<h1> Student List </h1>
{% if student_list %}
<ul>
    {% for student in student_list %}
    <li>
        <a href="{{ student.get_absolute_url }}">{{ student.name }}</a>
    </li>

    {% endfor %}
</ul>
{% else %}
<p> There are no students registered. </p>
{% endif %}
{% endblock %}
```

This will then display all of the students that are registered to the database.

Display Student details:

In order to display student details, we need to create another HTML template. Inside of the templates folder in the Portfolio_app directory, create a new HTML template called student_details.html. Inside of that file should include the following code:
```html
{% extends 'portfolio_app/base_template.html' %}

{% block content %}

<h1> Student: {{ student.name }} </h1>

<p><strong>Email:</strong> {{ student.email }}</p>
<p><strong>Major:</strong> {{ student.major }}</p>
<p><strong>Portfolio:<a href="{{ student.portfolio.get_absolute_url }}">{{ student.portfolio.title }} </a>

{% endblock %}
```
This will then show the major, email, and a link to the student's portfolio.

After that update the urls.py file to include the following:
```
    path('students/', views.StudentListView.as_view(), name='student'),
    path('student/<int:pk>', views.StudentDetailView.as_view(), name='student-detail'),
```
# Form to create portfolio/project, Form to delete project
Contributors: Aidan Meshberg   

The create form isn't too bad, as it's very the same as the update project code:

```
{% extends "portfolio_app/base_template.html" %}

{% block content %}

<body>
    <h2>Create New Project</h2>
    <form method="post">
        {% csrf_token %}
        {{ form.as_p }}
        <button type="submit">Create</button>
    </form>
</body>
{%endblock%}

```

Just replace the word "Create new" and "create" with whatever you need.<br>
Next is the linking code in views.py
```
def add_project(request):
    port_id = request.GET.get('button_id')

    if request.method == 'POST':
        form = AddProject(request.POST)
        if form.is_valid():
            newProject = form.save(commit = False)
            newProject.portfolio_id = port_id
            newProject.save()

            url = request.session.pop('current_url', '/') + 'port_details?button_id=' + port_id

            return redirect(url)
    else:
        form = AddProject()
    return render(request, 'portfolio_app/add_project.html', {'form': form})
```
This code is making sure the filled out form is valid and then sending you back to the portfolio you came from<br><br>
Deleting though is a whole different, first here is the code for the delete html page
```
{% extends "portfolio_app/base_template.html" %}

{% block content %}

<h1> Are you sure you want to delete: </h1>
<h2> {{ project.title }}
<br>

<a href="{% url 'delete_project_confirm' %}?port={{ port }}&project={{ project.id }}" class="btn btn-primary">Delete</a>
<a href="{% url 'delete_project_cancel' %}?port={{ port }}&project={{ project.id }}" class="btn btn-primary">Cancel</a>

{%endblock%}
```
This is set up in a way to link to two different views in views.py, instead of doing an if statement I did two views. Why? honestly, idk, it just made more sense in my head<br>
here's all 3 views in views.py
```
def delete_project(request):
   port = request.GET.get('port_id')
   proj_id = request.GET.get('projects_id')
   project = Project.objects.get(id = proj_id)
   return render(request, 'portfolio_app/delete_project.html', {'project': project, 'port': port})



def delete_project_cancel(request):
   port_id = request.GET.get('port')
   proj_id = request.GET.get('project')
   project = Project.objects.get(id = proj_id)

   url = request.session.pop('current_url', '/') + 'port_details?button_id=' + port_id
   return redirect(url)



def delete_project_confirm(request):
   port_id = request.GET.get('port')
   proj_id = request.GET.get('project')
   project = Project.objects.get(id = proj_id)

   project.delete()

   url = request.session.pop('current_url', '/') + 'port_details?button_id=' + port_id
   return redirect(url)
```
the first one if for the delete landing page with two buttons, the two buttons have their own view, both will send you back to the portfolio when you're done, it's just a matter of deleting the project or not
 

# Update Form for Project/Portfolio
Contributors: Zach Snyder

First we will focus on updating a `project`.

Step 1: Create a form:
in `forms.py`, add the following code to create a form for the project model. The same form used to add a project can be the form used to update a project, and will be in this documentation. Here is the form code again:
```
from django import forms
from portfolio_app.models import *

class AddProject(forms.ModelForm):
    class Meta:
        model = Project
        fields = ['title', 'description']
        labels = {
            'title': 'Title',
            'description': 'Description'
        }
```


Step 2: Create a view:

Add the following code into the views.py file as a new view for the update form functionality. This will utilize the form we have just created and send it to the template for display. Make sure to import all models at the top of the `views.py` file by using 

```
from portfolio_app.forms import *
```

Here is the code for the new view:
```
def update_project(request):
    port_id = request.GET.get('port_id')
    proj_id = request.GET.get('project_id')
    proj= Project.objects.get(id = proj_id)
    if request.method == 'POST':
        form = AddProject(request.POST, instance=proj)
        if form.is_valid():
            form.save()
            url = request.session.pop('current_url', '/') + 'portfolio_details?button_id=' + port_id
            return redirect(url)
    
    else: 
         form = AddProject(instance=proj)
    return render(request, 'portfolio_app/update_project.html', {'form': form})
```
This URL return redirect logic will navigate back to the portfolio details where the update project button was pressed. This is done by the path extension `/portfolio_details` being appended with the `port_id` to return to displaying the portfolio that called the function.

Note: The button I use to navigate to the URL that calls this view has parameters `port_id` and `project_id` appended. Here is the code for the button that updates a project in my app:
```
 <a href="{% url 'update_project' %}?port_id={{ portfolio.id }}&project_id={{ i.id }}" class="btn btn-primary">Update</a>
```


Step 3: Add the URL to the path
In `urls.py`, add the following to the list of paths:
```
path('update_project', views.update_project, name = 'update_project'),
```


Step 4: Create the template
In the `templates\portfolio_app` directory, create an `update_project.html` file.

This template will extend the base class and display the form that the view gathered from the `forms.py` file. Here is my `update_project.html` template code:
```
{% extends "portfolio_app/base_template.html" %}

{% block content %}


<body>
    <h2>Update Project</h2>
    <form method="post">
        {% csrf_token %}
        {{ form.as_p }}
        <button type="submit">Update</button>
    </form>
</body>
{%endblock%}
```

Now your update button for projects should be working. Make sure to test and observe the correct changes in the database.



<h2>Update Portfolio Implementation</h2>
A similar process can be followed for updating the `portfolio`.
This is my line of code for the button that navigates to the `update_portfolio` route:
```
<a href="{% url 'update_portfolio' %}?button_id={{port.id}}&student_id={{student.id}}" class="btn btn-primary">Update Portfolio</a></p>
```
This sends in `port.id` so I know which `portfolio` I am updating, and `student.id` so I know which `student` details page to return to after updating their portfolio.


Step 1: Create the portfolio update form. Below was mine:
```
class UpdatePortfolio(forms.ModelForm):
    class Meta:
        model = Portfolio
        fields = ['title', 'contact_email', 'is_active', 'about']
        labels = {'title': 'Title', 'contact_email' : 'Contact Email', 'is_active': 'Is Active', 'about' : 'About'}
```
Had there been a create portfolio that form could have been used here. In this instance there was not a pre-existing form.


Step 2: Create the view
Below was my view for updating the portfolio:
```
def update_portfolio(request):
    port_id = request.GET.get('button_id')
    stud_id = request.GET.get('student_id')
    
    port= Portfolio.objects.get(id = port_id)
    if request.method == 'POST':
        form = UpdatePortfolio(request.POST, instance=port)
        if form.is_valid():
            form.save()
            url = request.session.pop('current_url', '/') + 'student_details?student_id=' + stud_id
            return redirect(url)
    
    else: 
         form = UpdatePortfolio(instance=port)
    return render(request, 'portfolio_app/update_portfolio.html', {'form': form})
```


Step 3: Add the URL to the path
Add
```
path('update_portfolio', views.update_portfolio, name = 'update_portfolio')
```
to the list in `urls.py`


Step 4: Create the HTML template
This is the exact same code as updating the project. The only difference is the heading saying `Update Portfolio` rather than `Update Project`
Here was my template:
```
{% extends "portfolio_app/base_template.html" %}

{% block content %}


<body>
    <h2>Update Portfolio</h2>
    <form method="post">
        {% csrf_token %}
        {{ form.as_p }}
        <button type="submit">Update</button>
    </form>
</body>
{%endblock%}
```

Now your button to update portfolios should work. Test and confirm results in the database.