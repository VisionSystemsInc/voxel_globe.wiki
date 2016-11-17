# Creating a New Django App

Here is how to create a new app with a form, with an endpoint to handle the form submission, an html template, 

## Adding a new app

1. `./just manage startapp {app_name}`
1. Edit `voxel_globe/vip/urls.py`, add a new `url` to the `urlpatterns` tuple
1. Add the order url entry

    ```python
    url(r'^apps/{app_name}/', 
        include('voxel_globe.{app_name}.urls', 
        namespace='{app_name}')),
    ```

1. Create and edit `voxel_globe/{app_name}/urls.py` to contain the new django endpoints, typically

    ```python
    from django.conf.urls import url
    import voxel_globe.{app_name}.views as views

    urlpatterns = [
        url(r'^$', views.{my_page}, name='{my_page_name}'),
    ]
    ```

1. Edit `voxel_globe/{app_name}/views.py`, typically

  ```python
  from django.shortcuts import render, redirect
  from .forms import {AppName}Form

  def {my_page}(request):
    return render(request, '{app_name}/html/{my_page}.html',
                  {'title': 'Voxel Globe - {App Title here}',
                   'page_title': 'Voxel Globe - {App Page Title here}'})
  ```

1. Create and edit `voxel_globe/{app_name}/templates/{app_name}/html/{my_page}.html`

  ```django
  {% extends "main/common_header.html" %}
  {% load staticfiles %}

  <!-- Include the client side javascript code -->
  {% block includes %}

  <style>
  </style>

  {% endblock %}

  {%block globalfunctions %}
  // Global functions defined outside of the jquery document ready function can be put here.
  {% endblock %}

  {% block javascript %}

  {% endblock %}

  {% block content %}
  <div id="mainContainer" class="main-content">

  <h1>hi</h1>

  </div>
  {% endblock %}
  ```

1. Finally, edit `vip/settings.py` and add `voxel_globe.{app_name}` to `INSTALLED_APPS`
1. Restart the uwsgi and asgi daemon

## Adding a page with a form

Here is an example form just to give you an idea

1. Create and edit `voxel_globe/{app_name}/forms.py` to add the order form, for example

  ```python
  from django import forms
  import voxel_globe.meta.models as models

  class {AppName}Form(forms.Form):
    image = forms.ModelChoiceField(label="Height image", 
        queryset=models.Image.objects.filter(name__startswith='Height Map').order_by('name'))
  ```

1. Edit `voxel_globe/{app_name}/views.py`, typically

  ```python
  def {my_form}(request):
    auto_open = False

    if request.method == 'POST':
      form = {AppName}Form(request.POST)

      if form.is_valid():
        import voxel_globe.{app_name}.tasks as tasks

        image_id = form.data['image']

        task = tasks.{task_name}.apply_async(args=(image_id,))
        auto_open = True
    else:
      form = {AppName}Form()

    return render(request, 'order/{app_name}/html/my_form.html',
                  {'title': 'Voxel Globe - {App Title here}',
                   'page_title': 'Voxel Globe - {App Page Title here}',
                   'form':form, 'task_menu_auto_open': auto_open})
  ```

1. Create and edit `voxel_globe/{app_name}/templates/{app_name}/html/my_form.html`

  ```django
  {% extends "main/common_header.html" %}
  {% load staticfiles %}

  <!-- Include the client side javascript code -->
  {% block includes %}

  <style>
  </style>

  {% endblock %}

  {%block globalfunctions %}
  // Global functions defined outside of the jquery document ready function can be put here.
  {% endblock %}

  {% block javascript %}

  {% endblock %}

  {% block content %}
  <div id="mainContainer" class="main-content">
    <form action="{% url '{app_name}:{my_form_name}' %}" method="post">
      {% csrf_token %}
      <table>
      {{ form.as_table }}
      </table>
      <input type="submit" value="Submit" />
    </form>
  </div>
  {% endblock %}
  ```

1. Add the new url to `voxel_globe/{app_name}/urls.py`

    ```python
        url(r'^$', views.{my_form}, name='{my_form_name}'),
    ```

## Adding an order status page

#TODO This section is not right yet

1. Create and edit `voxel_globe/{app_name}/templates/{app_name}/html/order_status.html`, for example

    ```django
    {% extends "main/common_header.html" %}
    {% load staticfiles %}

    {% block includes %}
    <META http-equiv="refresh" content="5">
    {% endblock %}

    {% block content %}
    <div id="mainContainer" class="main-content">

    Task ID: {{ task.task_id }}<BR>
    {% if task.state == "FAILURE" %}
      State: {{ task.state }}<BR>
      Reason: {{ task.result }}<BR>
    {% elif task.state == "INITIALIZE" %}
      State: {{ task.state }}<BR>
      Stage: {{ task.result.stage }} {{ task.result.i }}/{{task.result.total }}<BR>
    {% elif task.state == "PRELOADING" %}
      State: {{ task.state }}<BR>
      Stage: {{ task.result.stage }} {{ task.result.i }}/{{task.result.total }}<BR>
    {% elif task.state == "PROCESSING" %}
      State: {{ task.state }}<BR>
      Stage: {{ task.result.stage }} {{ task.result.i }}/{{task.result.total }}<BR>
      {% if task.result.stage == "update" or task.result.stage == "color_update" %}
      Image: {{ task.result.image }}/{{task.result.images }}
      {% endif %}
    {% else %}
      State: {{ task.state }}<BR>
      Result: {{ task.result }}<BR>
    {% endif %}

    </div>
    {% endblock %}
    ```

## Adding models for your app

1. Add any models you will need to the newly created `models.py` (uncommon)

## Adding an entry on the main page

1. Edit `voxel_globe/main/templates/main/html/index.html` and add the new url to the main page

    ```html
    <li><a href="{% url '{app_name}:make_order' %}">Order {App Name}</a></li>
    ```

## Adding a Processing Task ##

1. Create `voxel_globe/{app_name}/__init__.py` 
2. Create and edit `voxel_globe/{app_name}/tasks.py`, for example

    ```python
    import os
    from os import environ as env

    from celery.utils.log import get_task_logger
    logger = get_task_logger(__name__)
    import logging

    from voxel_globe.common_tasks import shared_task, VipTask

    @shared_task(base=VipTask, bind=True)
    def {task_name}(self, voxel_world_id, prob=0.5):
        pass
    ```

3. Finally, edit `vip/settings.py` and add `voxel_globe.{app_name}` to `INSTALLED_APPS`
4. Restart celery workers

## Advance celery routing ###

It's really easy to route a task to a specific key.

```python
@shared_task(base=VipTask, bind=True, routing_key="gpu")
```