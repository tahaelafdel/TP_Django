# Projet E-commerce — Django (Ateliers 1 & 2)

Projet Django réalisé dans le cadre des Ateliers 1 et 2 (Développement Web Python — A. BOUSSELHAM).  
**Atelier 1** : mise en place du projet (framework Django, architecture MVT, création du projet et de l’application `products`, URLs, vues et templates de base).  
**Atelier 2** : gestion et récupération de données (modèles, migrations, admin, vues produits/catégories, templates, médias). L’application affiche les produits et catégories avec gestion des images.

---

## Cloner depuis GitHub

```bash
git clone https://github.com/VOTRE_UTILISATEUR/ecommerce_project.git
cd ecommerce_project
```

Ensuite suivre la section **Installation** ci-dessous (environnement virtuel, dépendances, migrations, runserver). Les commandes `manage.py` s’exécutent dans le sous-dossier `ecommerce/`.

---

## Prérequis

- Python 3.x
- pip

---

## Installation

1. **À la racine du dépôt** (dossier où se trouvent `README.md` et `requirements.txt`), créer et activer un environnement virtuel :
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```
   (Sous Linux/macOS : `source venv/bin/activate`.)

2. **Installer les dépendances :**
   ```bash
   pip install -r requirements.txt
   ```

3. **Se placer dans le projet Django** et appliquer les migrations :
   ```bash
   cd ecommerce
   python manage.py migrate
   ```

4. **Lancer le serveur :**
   ```bash
   python manage.py runserver
   ```

5. **Accéder à l’application :**
   - Page des produits : http://127.0.0.1:8000/products/
   - Admin Django : http://127.0.0.1:8000/admin/ (créer un superutilisateur avec `python manage.py createsuperuser` si besoin)

Le dossier `ecommerce/images/products/` est créé automatiquement au premier upload d’image via l’admin (ou vous pouvez le créer à la main).

---

## Structure du projet

À la racine du dépôt après clonage : `requirements.txt`, `README.md`, `screenshots/`, et le dossier `ecommerce/` ci-dessous.

```
ecommerce/
├── manage.py
├── images/                 # Dossier des fichiers médias (upload)
│   └── products/           # Images des produits
├── ecommerce/              # Paramètres du projet Django
│   ├── settings.py
│   └── urls.py
└── products/               # Application « produits »
    ├── models.py           # Modèles Category et Product
    ├── views.py            # Vues product_list, product_detail, category_list, category_detail
    ├── urls.py             # Routes de l’application products
    ├── admin.py            # Enregistrement Product et Category dans l’admin
    └── templates/
        ├── product_list.html
        ├── product_detail.html
        ├── category_list.html
        └── category_detail.html
```

---

## Ce qui a été réalisé (rapport)

Les sections suivantes décrivent le travail des **Ateliers 1 et 2**, avec les extraits de code correspondants.

---

## Atelier 1 — Mise en place du projet Django

### Contexte (Atelier 1)

- **Framework Django** : cadre de travail web (rapidité, organisation MVT, interface d’administration, écosystème Python).
- **Architecture MVT** : **Model** (accès aux données), **View** (logique métier, interaction modèle/template), **Template** (présentation). L’URL est mappée vers une vue qui utilise le modèle et renvoie un template.

### Réalisations Atelier 1

1. **Environnement** : pip, virtualenv, création du dossier `ecommerce_project`, environnement virtuel (`myenv` ou `venv`), installation de Django.
2. **Projet Django** : `django-admin startproject ecommerce` → structure avec `manage.py`, `ecommerce/settings.py`, `ecommerce/urls.py`, `ecommerce/wsgi.py`.
3. **Application `products`** : `python manage.py startapp products` → structure (models, views, admin, migrations, etc.), puis ajout de `'products'` dans `INSTALLED_APPS` du `settings.py`.
4. **URLs et vues** :
   - Dans le projet : inclusion des URLs de l’application (ex. `path('products/', include('products.urls'))`).
   - Dans `products` : définition des routes (liste des produits, détail produit par `id`) et des vues correspondantes dans `views.py`.
5. **Templates** : dossier `products/templates/` avec `product_list.html` (liste) et `product_detail.html` (détail d’un produit).
6. **Test** : `python manage.py runserver`, puis accès à `http://localhost:8000/products/` et `http://localhost:8000/products/1`.

Le projet actuel prolonge ces bases avec les modèles, l’admin et les pages catégories (Atelier 2).

---

## Atelier 2 — Gestion et récupération de données

### 1. Création des modèles (Travail 1)

- **Modèle `Product`** dans `products/models.py` :
  - `name` (CharField), `description` (TextField), `price` (DecimalField), `stock` (PositiveIntegerField)
  - `image` (ImageField, upload vers `products/`), `category` (ForeignKey vers Category), `created_at` (DateTimeField)

- **Modèle `Category`** (Travail 3) :
  - `name` (CharField, unique), `description` (TextField, optionnel), `created_at` (DateTimeField)
  - Relation plusieurs-à-un : un produit appartient à une catégorie, une catégorie a plusieurs produits.

**Extrait — `ecommerce/products/models.py` :**

```python
from django.db import models


class Category(models.Model):
    name = models.CharField(max_length=100, unique=True)
    description = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.name


class Product(models.Model):
    name = models.CharField(max_length=255)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    stock = models.PositiveIntegerField()
    image = models.ImageField(upload_to='products', blank=True, null=True)
    category = models.ForeignKey(Category, on_delete=models.CASCADE, related_name='products')
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.name
```

### 2. Migrations (Travail 2 et 3)

- Utilisation de `makemigrations` et `migrate` pour créer et mettre à jour les tables en base (SQLite par défaut).

**Commandes exécutées :**

```bash
cd ecommerce
python manage.py makemigrations
python manage.py migrate
```

### 3. Administration Django (Travail 3)

- `Product` et `Category` enregistrés dans `admin.py` avec listes, filtres et champs de recherche.

**Extrait — `ecommerce/products/admin.py` :**

```python
from django.contrib import admin
from .models import Category, Product


@admin.register(Category)
class CategoryAdmin(admin.ModelAdmin):
    list_display = ('name', 'created_at')
    search_fields = ('name',)


@admin.register(Product)
class ProductAdmin(admin.ModelAdmin):
    list_display = ('name', 'price', 'stock', 'category', 'created_at')
    list_filter = ('category',)
    search_fields = ('name', 'description')
```

### 4. Vues et routes (Travail 5)

- **Vues** dans `products/views.py` :
  - `product_list` : liste de tous les produits (avec catégorie).
  - `product_detail` : détail d’un produit par `id`.
  - `category_list` : liste de toutes les catégories.
  - `category_detail` : détail d’une catégorie et liste de ses produits.

- **Routes** dans `products/urls.py` :
  - `/products/` → liste des produits
  - `/products/<id>` → détail produit
  - `/products/categories/` → liste des catégories
  - `/products/categories/<id>` → détail catégorie

**Extrait — `ecommerce/products/views.py` :**

```python
from django.shortcuts import render, get_object_or_404
from .models import Product, Category


def product_list(request):
    products = Product.objects.select_related('category').all()
    return render(request, 'product_list.html', {'products': products})


def product_detail(request, id):
    product = get_object_or_404(Product, pk=id)
    return render(request, 'product_detail.html', {'product': product})


def category_list(request):
    categories = Category.objects.all()
    return render(request, 'category_list.html', {'categories': categories})


def category_detail(request, id):
    category = get_object_or_404(Category, pk=id)
    return render(request, 'category_detail.html', {'category': category})
```

**Extrait — `ecommerce/products/urls.py` :**

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.product_list, name='product_list'),
    path('<int:id>', views.product_detail, name='product_detail'),
    path('categories/', views.category_list, name='category_list'),
    path('categories/<int:id>', views.category_detail, name='category_detail'),
]
```

### 5. Templates (Travail 6)

- **product_list.html** : liste des produits avec catégorie, prix et lien vers le détail de chaque produit ; lien vers la liste des catégories.
- **product_detail.html** : affichage du détail d’un produit (nom, catégorie, description, prix, stock, image si présente).
- **category_list.html** : liste des catégories avec lien vers le détail de chaque catégorie ; lien vers la liste des produits.
- **category_detail.html** : nom et description de la catégorie et liste des produits de cette catégorie avec liens vers leur détail.

**Extrait — `ecommerce/products/templates/product_list.html` :**

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Liste des produits</title>
</head>
<body>
    <h1>Liste des produits</h1>
    <p><a href="{% url 'category_list' %}">Voir les catégories</a></p>
    <ul>
        {% for product in products %}
        <li>
            {{ product.name }} — {{ product.category.name }} ({{ product.price }} €)
            <a href="{% url 'product_detail' product.id %}">Détails</a>
        </li>
        {% empty %}
        <li>Aucun produit.</li>
        {% endfor %}
    </ul>
</body>
</html>
```

**Extrait — `ecommerce/products/templates/product_detail.html` :**

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>{{ product.name }}</title>
</head>
<body>
    <p><a href="{% url 'product_list' %}">Retour à la liste</a></p>
    <h1>{{ product.name }}</h1>
    <p>Catégorie : {{ product.category.name }}</p>
    <p>{{ product.description }}</p>
    <p>Prix : {{ product.price }} €</p>
    <p>Stock : {{ product.stock }}</p>
    {% if product.image %}
    <img src="{{ product.image.url }}" alt="{{ product.name }}">
    {% endif %}
</body>
</html>
```

**Extrait — `ecommerce/products/templates/category_list.html` :**

```html
<h1>Liste des catégories</h1>
<p><a href="{% url 'product_list' %}">Voir les produits</a></p>
<ul>
    {% for category in categories %}
    <li>
        {{ category.name }}
        <a href="{% url 'category_detail' category.id %}">Détails</a>
    </li>
    {% empty %}
    <li>Aucune catégorie.</li>
    {% endfor %}
</ul>
```

**Extrait — `ecommerce/products/templates/category_detail.html` :**

```html
<h1>{{ category.name }}</h1>
{% if category.description %}
<p>{{ category.description }}</p>
{% endif %}
<h2>Produits</h2>
<ul>
    {% for product in category.products.all %}
    <li>
        <a href="{% url 'product_detail' product.id %}">{{ product.name }}</a> — {{ product.price }} €
    </li>
    {% empty %}
    <li>Aucun produit dans cette catégorie.</li>
    {% endfor %}
</ul>
```

### 6. Fichiers médias et images (Travail 6)

- **Pillow** : installé pour le traitement des images (présent dans `requirements.txt`).
- **Dossier** : `ecommerce/images/products/` pour stocker les images uploadées.
- **Paramètres** dans `settings.py` :
  - `MEDIA_ROOT = BASE_DIR / 'images'`
  - `MEDIA_URL = '/media/'`
- **URLs** : dans `ecommerce/urls.py`, en mode `DEBUG`, les fichiers sous `MEDIA_ROOT` sont servis sous `/media/`.

**Dépendances — `requirements.txt` (Pillow pour les images) :**

```text
asgiref==3.11.1
Django==6.0.3
pillow==12.1.1
sqlparse==0.5.5
tzdata==2025.3
```

**Extrait — `ecommerce/ecommerce/settings.py` (fins de fichier) :**

```python
STATIC_URL = 'static/'

MEDIA_ROOT = BASE_DIR / 'images'
MEDIA_URL = '/media/'
```

**Extrait — `ecommerce/ecommerce/urls.py` :**

```python
from django.conf import settings
from django.conf.urls.static import static
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('products/', include('products.urls')),
]

if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

### 7. Connexion MySQL (Travail 7 — optionnel)

- Non réalisée dans ce README. Le projet utilise SQLite par défaut. Pour passer à MySQL, il faut modifier `DATABASES` dans `settings.py`, créer la base `db_ecommerce` (par exemple via phpMyAdmin) et installer `mysqlclient`.

---

## Captures d’écran des interfaces web

Captures présentes dans le dossier `screenshots/` du projet.

---

### Connexion à l’administration Django  
*URL : http://127.0.0.1:8000/admin/*

![Page de connexion admin](screenshots/page_admin_connexion.png)

---

### Interface d’administration Django

![Django Administration](screenshots/Django_Administration.png)

---

### Ajout d’une catégorie (admin)

![Add Category](screenshots/Add_Category.png)

---

### Liste des catégories  
*URL : http://127.0.0.1:8000/products/categories/*

![Category list](screenshots/Category_list.PNG)

---

### Création d’un produit (admin)

![Creation produit](screenshots/creation_produit.png)

---

### Produit créé

![Produit créé](screenshots/produit_cree.png)

---

## Dépôt GitHub — ce qui n’est pas versionné

Le fichier `.gitignore` exclut notamment du dépôt :

- **Environnements virtuels** : `venv/`, `myenv/`, `.env/`
- **Python** : `__pycache__/`, `*.pyc`
- **Django** : `db.sqlite3`, `*.log`, dossiers `media/` et `images/` (fichiers uploadés)
- **IDE / OS** : `.vscode/`, `.idea/`, `.DS_Store`, `Thumbs.db`
- **Secrets** : fichiers `.env` et `*.env`

Après clonage, il faut donc réinstaller les dépendances, réappliquer les migrations et éventuellement recréer un superutilisateur pour l’admin.

---

## Références

- **Atelier 1** : Django — Framework, architecture MVT, création projet et application (Développement Web Python 2025 — A. BOUSSELHAM).
- **Atelier 2** : Gestion et récupération de données (Développement Web Python 2026 — Mr. BOUSSELHAM).
