## [Django](https://www.djangoproject.com)
### Why Django?

The main contenders for web frameworks that we were considering were: Django and Flask. We chose Django because one of our team members, Alex Grant, had a significant amount of prior experience working with Django. The ease and stability of Django has served our app well. 

### How Django?

Django is [far too complex](https://docs.djangoproject.com/en/1.11/topics/) to explain in detail, but here is an overview of the main parts. If you are considering writing a web app with Django, we recommend you read through all of the topic guides. Anyway, the main components of the Django framework are:
* models
* URL files
* templates
* views

To understand the basics of how these components interact, let's pretend we want to make a webpage where we can input a list of your favorite books and display the list. 

Once you have the html and CSS for the page, you need to create a view in views.py. Here is an example of a view. 
```
def index(request):
    return render(
        request,
        'tutor/index.html',
        {"Subjects": list(models.Subject.objects.all())})
```
The view renders the web page with the correct html file (in this example, index.html) with the context (in this example the context is {"Subjects": list(models.Subject.objects.all())}). 


## [Spirit](https://github.com/nitely/Spirit)
### Why Spirit?

### How Spirit?

## [Django Private Chat](https://github.com/Bearle/django-private-chat)
### Why Django Private Chat?

### How Django Private Chat?

