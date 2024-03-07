
# Bootstrap 5 for Mac
Contributors: Adam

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

Make sure bootstrap was installed in `djvenv` as a santity check you can also add bootstrap to `venv`
<img width="640" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/a97ea635-a280-4305-854f-50b9a80e0313">

<img width="640" alt="image" src="https://github.com/arsmith781/Five-Guys/assets/92188553/7ee1c9fe-82de-4bbf-afd1-2c8ed48ae4ff">

 
