# E-Commerce Project

A Django-based e-commerce web application with product listing and product detail pages.

## Tech Stack

- **Python** 3.14
- **Django** 6.0.3
- **SQLite** (default database)

## Project Structure

```
ecommerce_project/
├── ecommerce/
│   ├── ecommerce/          # Project configuration
│   │   ├── settings.py
│   │   ├── urls.py
│   │   ├── wsgi.py
│   │   └── asgi.py
│   ├── products/            # Products app
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   ├── admin.py
│   │   └── templates/
│   │       ├── product_list.html
│   │       └── product_detail.html
│   ├── manage.py
│   └── db.sqlite3
├── requirements.txt
└── README.md
```

## Features

- Product listing page (`/products/`)
- Product detail page (`/products/<id>`)
- Django admin interface (`/admin/`)

## Getting Started

### Prerequisites

- Python 3.10+

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/<your-username>/ecommerce_project.git
   cd ecommerce_project
   ```

2. **Create and activate a virtual environment**

   ```bash
   python -m venv myenv

   # Windows
   myenv\Scripts\activate

   # macOS / Linux
   source myenv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Run migrations**

   ```bash
   cd ecommerce
   python manage.py migrate
   ```

5. **Start the development server**

   ```bash
   python manage.py runserver
   ```

6. **Open your browser** and navigate to `http://127.0.0.1:8000/products/`

## Available Routes

| URL                  | Description            |
| -------------------- | ---------------------- |
| `/admin/`            | Django admin panel     |
| `/products/`         | Product list page      |
| `/products/<int:id>` | Product detail page    |

## License

This project is open source and available under the [MIT License](LICENSE).

