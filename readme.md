# Práctica m60

## ¿Qué tal practicar?

#### ¡Bienvenidos a la actividad práctica del módulo!

**Objetivo**

El objetivo de esta actividad es que uses Filtros, Ciclos For, Herencia e Include con variables en tus Templates.

**Paso a paso:**

* Crea un Template donde uses Filtros.
* Añade ciclos for y alguno de los atributos para saber si la iteración es divisible entre un número que tú decidas.
* Crea un template con el código reutilizable para muchos templates y haz que tus templates hereden de ese template base.
* Usa el comando include dentro de tus templates pasando variables a través de los diferentes templates, de forma que los templates sean específicos y fáciles de mantener en el futuro.
* Añade el código de tu proyecto de Github con el nombre “Django Templates”
* En un archivo de Word pon el link a tu repositorio y copia y pega el código que creaste en VSCode
* Al finalizar, guarda y contesta la evaluación que encontrarás en la plataforma. Recuerda que esta actividad no se envía al tutor.

**¿Cómo presentar su entrega?**

Un Word con los siguientes puntos:

* Link a tu repositorio de Github con el Jupyter Notebook
* Copia y pega tu código en el archivo de Word

**Tiempo estimado de resolución: **90 minutos

---

## Comenzando

Lo primero que he hecho fue crear el ambiente virtual e instalarle los requerimientos que hasta ahora hemos trabajado con los siguientes comandos:

```
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
```

Así que con el contenedor activo empecé a trabajar

En este punto tenía una pregunta, ¿qué template hacer? podría ser cualquier cosa, pero dado que buscamos hacer un ecommerce, lo más logica sería algo relacionado, como mostrar productos de la base de datos, y ¿entonces dónde hacerlo?, en una nueva app? o en una existente? quizá podríamos hacerlo en la app existente products, como en las primeras lecciones.

### 05-practice-m60\ecommerce_project\product\views.py

Así que creamos una vista sencilla en products para dar lugar a la visualización del catálogo de la base de datos

Aquí solo quería crear una base para  asegurarme de que todo esta conectado y funcionando antes de empezar a pulir los detalles

```python
from django.shortcuts import render
from django.views.generic import ListView
from .models import Product

# Create your views here.
class ProductListView(ListView): 
    model = Product
    template_name = "product/product_list.html"
```

### 05-practice-m60\ecommerce_project\templates\product\product_list.html

Adicionalmente copie un template básico y genérico

```html
<h1>Catálogo de productos</h1>

{% for object in object_list %}
<li>{{ object.pk }} -- {{object.title}} -- {{ object.slug }}</li>
{% endfor %}

```

### 05-practice-m60\ecommerce_project\product\urls.py

Cree un archivo de urls sencillo

```python
from django.urls import path
from product.views import ProductListView

urlpatterns = [
    path("", ProductListView.as_view(), name="example_product_list"),
]
```

### 05-practice-m60\ecommerce_project\ecommerce_project\urls.py

Añadí las urls locales a las globales

```python
from django.contrib import admin
from django.urls import path, include


urlpatterns = [
    path("admin/", admin.site.urls),
    path("sales/", include("sales.urls")),
    path("register/", include("forms.urls")),
    path("products/", include("product.urls")), #<--- añadido
]

```

## Desarrollando la verdadera activadad

Una vez que verificamos que todo estaba funcionando, modifiqué la vista para hacer una prueba de modificar el contexto y poder enviar una variable al template

### 05-practice-m60\ecommerce_project\product\views.py

```python
from django.shortcuts import render
from django.views.generic import ListView
from .models import Product


class ProductListView(ListView): 
    model = Product
    template_name = "product/product_list.html"

    # modificamos el contexto para añadir un título
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context["title"] = "CATÁLOGO DE PRODUCTOS"
        return context
```

### 05-practice-m60\ecommerce_project\templates\product\product_list.html

Y preparé el template para recibir la variable title

```html

<h2>
    {{ title }}
</h2>

{% for object in object_list %}
<li>{{ object.pk }} -- {{object.title}} -- {{ object.slug }}</li>
{% endfor %}

```

## Añade ciclos for y alguno de los atributos para saber si la iteración es divisible entre un número que tú decidas.

### 05-practice-m60\ecommerce_project\templates\product\product_list.html

```html
<h1>{{ title }}</h1>

{% for object in object_list %} 
{% if forloop.counter|divisibleby:3 %}
<li>
  {{ forloop.counter }} -- {{object.title}} -- {{ object.slug }} -- Este producto <strong> SI</strong> es
  divisible por 3
</li>
<br>
{% else %}
<li>
  {{ forloop.counter }} -- {{object.title}} -- {{ object.slug }} -- Este producto <strong> NO </strong> 
  es divisible por 3
</li>
<br>
{% endif %} 
{% endfor %}

```

## Crea un template con el código reutilizable para muchos templates y haz que tus templates hereden de ese template base.

### 05-practice-m60\ecommerce_project\templates\product\base.html

Primeramente creamos el template base.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{ title }}</title>
</head>
<body>
    <header>
        <h1>{{ title }}</h1>
        <h2>Encabezado</h2>
        <i>Aquí podríamos insertar el logo, un menú de navegación y una barra de búsqueda</i>
    </header>
    <main>
        {% block content %}
        {% endblock content %}
    </main>
    <footer>
        <h2>Pie de página</h2>
        <i>Aquí podríamos insertar información de contacto, enlaces a redes sociales y derechos de autor</i>
    </footer>
</body>
</html>
```

### 05-practice-m60\ecommerce_project\templates\product\product_list.html

Y lo heredamos en la lista de productos

```html
<!-- Heredamos de base.html -->
{% extends "product/base.html" %}
<h1>{{ title }}</h1>

<!-- Sobreescribimos el bloque de contenido -->
{% block content %}
<h2>
    Listado de productos 
</h2>
<p>Contenido principal</p>
{% for object in object_list %} 
{% if forloop.counter|divisibleby:3 %}
<li>
  {{ forloop.counter }} -- {{object.title}} -- {{ object.slug }} -- Este producto <strong> SI</strong> es
  divisible por 3
</li>
<br>
{% else %}
<li>
  {{ forloop.counter }} -- {{object.title}} -- {{ object.slug }} -- Este producto <strong> NO </strong> 
  es divisible por 3
</li>
<br>
{% endif %} 
{% endfor %}

{% endblock content %}
```

## Usa el comando include dentro de tus templates pasando variables a través de los diferentes templates, de forma que los templates sean específicos y fáciles de mantener en el futuro.

### 05-practice-m60\ecommerce_project\templates\product\product_card.html

Creamos un template extra para pasar la variable entre más de un template

```html 
<!-- Variable compartida entre templates -->
<p>
    Sitio visitado el: {{ visited_at }}
</p>
<hr>
{% for object in object_list %} 
{% if forloop.counter|divisibleby:3 %}
<li>
  {{ forloop.counter }} -- {{object.title}} -- {{ object.slug }} -- Este producto <strong> SI</strong> es
  divisible por 3
</li>
<br>
{% else %}
<li>
  {{ forloop.counter }} -- {{object.title}} -- {{ object.slug }} -- Este producto <strong> NO </strong> 
  es divisible por 3
</li>
<br>
{% endif %} 
{% endfor %}
```

### 05-practice-m60\ecommerce_project\templates\product\product_list.html

Por lo tanto, modificamos el template de listado:

```html 
<!-- Heredamos de base.html -->
{% extends "product/base.html" %}
<h1>{{ title }}</h1>

{% block content %}
<h2>
    Listado de productos 
</h2>
<p>Contenido principal</p>

<ul>
    {% include "product/product_card.html" with visited_at=today %}
</ul>

{% endblock content %}
```
