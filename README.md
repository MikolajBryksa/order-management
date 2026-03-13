# Order Management

An **order management system** designed for a company that produces advertising materials such as nameplates, diplomas, plexiglass signs, letters, and statuettes. The application streamlines the entire order fulfillment process from initial valuation to final shipment. It facilitates collaboration between sales, graphics, and production departments by providing real-time order tracking, status updates, and communication tools. The system validates entered data and reduces the number of manual activities required for order processing.

## Tech Stack

- **Python** 3.9.15
- **Django** 4.1.1 for backend and frontend
- **PostgreSQL** for database management
- **Gunicorn** as the WSGI HTTP server
- **pytest** and **pytest-django** for testing

## Features

- Create and edit orders with assigned seller and designer
- Track order status through 12 stages: Valuation → New → Urgent → Drawing → Incomplete → Designed → Evaluation → Improvement → Accepted → Production → Packed → Sent
- Detailed item specifications including type, material, thickness, color, dimensions, and marking
- Support for various product types: nameplates, diplomas, plexiglass, letters, statuettes, plates, boards, and more
- Material options: aluminium, laminate, dibond, polycarbonate, plexiglass, and custom materials
- Comment system for order communication with author attribution
- Archive for completed (sent) orders
- Search functionality for finding orders
- Statistics dashboard for sellers and designers
- Customer address management
- User authentication and authorization with permission levels

## Setup

### Requirements

Before you begin, ensure you have met the following requirements:

- **Python**: 3.9.15

  ```
  python --version
  ```

- **pip**: Latest version

  ```
  pip --version
  ```

- **PostgreSQL**: Installed and running

  ```
  psql --version
  ```

### Installation

- **Clone the repository**:

  ```
  git clone https://github.com/MikolajBryksa/oms.git
  ```

- **Navigate to the project directory**:

  ```
  cd oms
  ```

- **Create a virtual environment**:

  ```
  python -m venv venv
  ```

- **Activate the virtual environment**:

  ```
  source venv/bin/activate
  ```

- **Install dependencies**:

  ```
  pip install -r requirements.txt
  ```

- **Set up environment variables**:

  ```
  Create a .env file in the root directory
  Add: DATABASE_URL=postgres://user:password@localhost:5432/oms_db
  Add: SECRET_KEY=your-secret-key-here
  ```

- **Create PostgreSQL database**:

  ```
  createdb oms_db
  ```

### Launch

- **Navigate to the Django project directory**:

  ```
  cd oms
  ```

- **Run database migrations**:

  ```
  python manage.py migrate
  ```

- **Create a superuser**:

  ```
  python manage.py createsuperuser
  ```

- **Compile translation files**:

  ```
  python manage.py compilemessages
  ```

- **Collect static files**:

  ```
  python manage.py collectstatic
  ```

- **Run the development server**:

  ```
  python manage.py runserver
  ```

- **Access the application**:

  ```
  http://127.0.0.1:8000
  ```

## Development

- **Run tests**:

  ```
  pytest
  ```

- **Create new migrations after model changes**:

  ```
  python manage.py makemigrations
  python manage.py migrate
  ```

- **Update translation files**:

  ```
  python manage.py makemessages -l pl
  Edit locale/pl/LC_MESSAGES/django.po
  python manage.py compilemessages
  ```

- **Access Django admin panel**:

  ```
  http://127.0.0.1:8000/admin
  Login with superuser credentials
  ```

- **Run development server with custom port**:

  ```
  python manage.py runserver 8080
  ```

## Publishing

This project uses **Heroku** as a cloud platform with **Gunicorn** as the WSGI server. Gunicorn acts as a gateway interface connecting Django with the web server, handling dynamic content while Heroku manages static files and serves as the web server.

- **Install Heroku CLI**:

  ```
  curl https://cli-assets.heroku.com/install-ubuntu.sh | sh
  ```

- **Verify installation**:

  ```
  heroku --version
  ```

- **Login to Heroku**:

  ```
  heroku login
  ```

- **Install required packages in virtual environment**:

  ```
  pip install gunicorn
  pip install django-heroku
  ```

- **If psycopg2 installation fails, install dependencies**:

  ```
  sudo apt-get update
  sudo apt-get install libpq-dev python-dev
  ```

- **Create runtime.txt file in root directory**:

  ```
  echo "python-3.9.15" > runtime.txt
  ```

- **Create Procfile in root directory**:

  ```
  echo "web: gunicorn --chdir oms oms.wsgi:application" > Procfile
  ```

- **Generate requirements.txt**:

  ```
  pip freeze > requirements.txt
  ```

- **Update settings.py with production configuration**:

  ```python
  # Add imports
  import django_heroku
  import dj_database_url

  # Configure static files
  STATIC_URL = '/static_files/'
  STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
  STATICFILES_DIRS = (os.path.join(BASE_DIR, 'static_files'),)

  # Configure Heroku settings
  django_heroku.settings(locals())

  # Set allowed hosts
  ALLOWED_HOSTS = ['https://oms-bryksa.herokuapp.com/']

  # Hide SECRET_KEY in environment variable
  SECRET_KEY = os.getenv("SECRET_KEY")
  ```

- **Create new Heroku application**:

  ```
  heroku create oms-bryksa
  ```

- **Verify Heroku remote is added to Git**:

  ```
  git remote -v
  ```

- **If Heroku remote is missing, add it manually**:

  ```
  git remote add heroku https://git.heroku.com/oms-bryksa.git
  ```

- **Set Python buildpack if language detection fails**:

  ```
  heroku buildpacks:set heroku/python
  ```

- **Commit and push to Heroku**:

  ```
  git add .
  git commit -am 'Heroku: start server'
  git push heroku main
  ```

- **To deploy a different branch (e.g., develop)**:

  ```
  git push heroku develop:main
  ```

- **Scale up the web dyno**:

  ```
  heroku ps:scale web=1
  ```

- **Add PostgreSQL database addon**:

  ```
  heroku addons:create heroku-postgresql:hobby-dev
  ```

- **Configure database credentials in Heroku**:

  ```
  Go to Heroku Dashboard > Resources > Heroku Postgres > Settings
  Copy database credentials
  ```

- **Set environment variables on Heroku**:

  ```
  heroku config:set SECRET_KEY=your-generated-secret-key
  heroku config:set DB_USER=your-db-user
  heroku config:set DB_PASSWORD=your-db-password
  heroku config:set DEBUG=False
  ```

- **Generate SECRET_KEY**:

  ```
  python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
  ```

- **Collect static files if needed**:

  ```
  python manage.py collectstatic
  ```

- **Run database migrations on Heroku**:

  ```
  heroku run python oms/manage.py migrate
  ```

- **Create superuser on Heroku**:

  ```
  heroku run python oms/manage.py createsuperuser
  ```

- **View application logs**:

  ```
  heroku logs --tail
  ```

- **Test application locally with Heroku environment**:

  ```
  heroku local
  ```

- **Open the deployed application**:

  ```
  heroku open
  ```

- **Access Heroku dashboard**:

  ```
  https://dashboard.heroku.com/apps/oms-bryksa
  ```
