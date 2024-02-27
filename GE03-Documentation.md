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


# Update Student Model
Contributors: Justin