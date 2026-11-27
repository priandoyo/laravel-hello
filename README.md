# PHP + Laravel Hello World
## A 60-Minute Hands-on Deployment Workshop

Build and deploy your first Laravel application using **Google Cloud Shell, GitHub, and Render**.

**Live Application:** https://laravel-hello.onrender.com/  
**GitHub Repository:** https://github.com/priandoyo/laravel-hello

---

## 1. Workshop Overview

This workshop demonstrates the complete journey of building a simple PHP application with Laravel and deploying it to the internet.

In approximately 60 minutes, participants will create a Laravel project, modify its application code, push the source code to GitHub, and deploy it using Render.

### Learning Objectives

By the end of this workshop, participants will be able to:

1. Understand the basic Laravel project structure.
2. Use Google Cloud Shell as a PHP development environment.
3. Create a Laravel application using Composer.
4. Understand Laravel routes and the application entry point.
5. Manage source code using Git and GitHub.
6. Understand Docker-based application deployment.
7. Deploy a Laravel application using Render Web Services.
8. Access a publicly available web application through HTTPS.

### Workshop Architecture

```text
+-----------------------+
|   Google Cloud Shell  |
|                       |
| PHP + Composer + Git  |
|                       |
| Create Laravel App    |
| Modify Application    |
+-----------+-----------+
            |
            | Git Push
            v
+-----------------------+
|        GitHub         |
|                       |
|  Source Code Repo     |
|  priandoyo/laravel-   |
|       hello           |
+-----------+-----------+
            |
            | Connect Repository
            v
+-----------------------+
|        Render         |
|                       |
|  Docker Build         |
|  Laravel Deployment   |
+-----------+-----------+
            |
            | HTTPS
            v
+-----------------------+
|   Live Application    |
|                       |
| Hello World Anjar     |
|    from Laravel!      |
+-----------------------+
```

---

## 2. Workshop Agenda (60 Minutes)

| Time | Activity | Description |
|---|---|---|
| 00–05 min | Introduction | Understand the architecture and workflow |
| 05–10 min | Environment Setup | Verify PHP, Composer, and Git |
| 10–25 min | Laravel Development | Create the project and build Hello World |
| 25–35 min | GitHub Integration | Push the application source code |
| 35–50 min | Render Deployment | Configure and deploy the application |
| 50–55 min | Testing | Open and verify the live application |
| 55–60 min | Discussion | Review the architecture and key concepts |

---

## 3. Development Environment: Google Cloud Shell

Google Cloud Shell provides a browser-based Linux terminal with development tools.

Open:

https://shell.cloud.google.com/

Verify the installed tools:

```bash
php -v
composer --version
git --version
```

Example environment used in this workshop:

```text
PHP 8.3.6 (cli)
Composer version 2.11.1
git version 2.43.0
```

The development environment consists of:

| Component | Purpose |
|---|---|
| PHP | Programming language |
| Composer | PHP dependency manager |
| Git | Source code version control |
| Laravel | PHP web application framework |

### Troubleshooting: SQLite PHP Extension

During the original exercise, Laravel initially reported:

```text
could not find driver
```

This was caused by a missing PHP SQLite extension.

Install it using:

```bash
sudo apt update
sudo apt install php8.3-sqlite3
```

Verify:

```bash
php -m | grep -i sqlite
```

You should see:

```text
pdo_sqlite
sqlite3
```

---

## 4. Create a Laravel Project

Use Composer to generate a new Laravel application:

```bash
composer create-project laravel/laravel laravel-hello
```

Navigate into the project directory:

```bash
cd laravel-hello
```

Explore the project:

```bash
ls -la
```

Some important Laravel files and directories:

| File / Directory | Purpose |
|---|---|
| `app/` | Application logic |
| `bootstrap/` | Application bootstrapping |
| `config/` | Configuration files |
| `public/` | Public entry point |
| `resources/` | Views and frontend resources |
| `routes/` | Application routes |
| `storage/` | Logs, cache, and generated files |
| `vendor/` | Composer dependencies |
| `.env` | Environment configuration |
| `artisan` | Laravel command-line interface |
| `composer.json` | PHP dependencies and project configuration |

---

## 5. Build the Hello World Application

In Laravel, HTTP routes define how the application responds to incoming requests.

Open:

```text
routes/web.php
```

Replace its contents with:

```php
<?php

use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return 'Hello World Anjar from Laravel!';
});
```

This route tells Laravel to return a simple text response whenever someone accesses the application's root URL (`/`).

### Generate the Laravel Application Key

Laravel uses an application key for encryption-related functionality.

Generate a key:

```bash
php artisan key:generate --show
```

Example output:

```text
base64:YOUR_GENERATED_APPLICATION_KEY
```

Keep the generated key private. You will use it as the `APP_KEY` environment variable in Render.

Do not commit your actual `.env` file or application key to GitHub.

### Configure the Local Environment

For this simple exercise, configure the session and cache drivers to use local files.

In `.env`:

```env
SESSION_DRIVER=file
CACHE_STORE=file
```

Clear cached configuration:

```bash
php artisan config:clear
```

### Run the Application

Start Laravel's development server:

```bash
php artisan serve --host=0.0.0.0 --port=8080
```

Open Cloud Shell Web Preview on port `8080`.

Expected output:

```text
Hello World Anjar from Laravel!
```

Congratulations! Your first Laravel application is running.

---

## 6. Source Code Management: GitHub

The next step is to publish the application source code.

GitHub repository:

https://github.com/priandoyo/laravel-hello

### Authenticate with GitHub

If you have not authenticated GitHub CLI in Cloud Shell:

```bash
gh auth login
```

Follow the browser-based authentication instructions.

Check authentication:

```bash
gh auth status
```

### Initialize and Push the Application

Navigate to the project directory:

```bash
cd ~/laravel-hello
```

Check Git status:

```bash
git status
```

If the project is not yet connected to a GitHub repository, initialize Git:

```bash
git init
git branch -M main
```

Add the GitHub repository as the remote:

```bash
git remote add origin https://github.com/priandoyo/laravel-hello.git
```

If an `origin` remote already exists, check it first:

```bash
git remote -v
```

Stage and commit the source code:

```bash
git add .
git commit -m "Initial Laravel Hello World application"
```

Push to GitHub:

```bash
git push -u origin main
```

Your source code should now be available at:

https://github.com/priandoyo/laravel-hello

### Git Workflow

The basic workflow is:

```text
Modify Code
    |
    v
git add .
    |
    v
git commit
    |
    v
git push
    |
    v
GitHub Repository
```

---

## 7. Deployment: Render Web Services

Render provides a platform to deploy web applications from source code repositories.

Open:

https://dashboard.render.com/

### Step 1. Create a New Web Service

1. Select **New**.
2. Select **Web Service**.
3. Connect your GitHub account if necessary.
4. Select `priandoyo/laravel-hello`.
5. Connect the repository.

### Step 2. Configure the Web Service

Use the following configuration:

| Setting | Value |
|---|---|
| Name | `laravel-hello` |
| Language | Docker |
| Branch | `main` |
| Region | Singapore |
| Root Directory | Leave blank |
| Instance Type | Free, if available |

Render uses the Dockerfile in the repository to build the application.

### Step 3. Dockerfile

The repository includes a `Dockerfile` in its root directory.

Its purpose is to:

1. Select a PHP runtime.
2. Install the required system dependencies.
3. Install PHP extensions.
4. Install Composer.
5. Copy the Laravel application.
6. Install Laravel dependencies.
7. Prepare Laravel storage directories.
8. Start the Laravel application.

The Dockerfile used in this exercise:

```dockerfile
FROM php:8.3-cli

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    unzip \
    libonig-dev \
    libxml2-dev \
    libsqlite3-dev \
    && docker-php-ext-install \
    mbstring \
    xml \
    pdo_sqlite \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Install Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Set working directory
WORKDIR /var/www/html

# Copy Laravel application
COPY . .

# Install Laravel dependencies
RUN composer install --no-dev --optimize-autoloader --no-interaction

# Prepare Laravel directories
RUN mkdir -p storage/framework/cache \
    storage/framework/sessions \
    storage/framework/views \
    bootstrap/cache \
    && chmod -R 775 storage bootstrap/cache

# Expose Render port
EXPOSE 10000

# Start Laravel
CMD ["sh", "-c", "php artisan serve --host=0.0.0.0 --port=${PORT:-10000}"]
```

### Step 4. Configure Environment Variables

In the Render service configuration, add these environment variables:

| Variable | Value |
|---|---|
| `APP_NAME` | `Laravel Hello World` |
| `APP_ENV` | `production` |
| `APP_DEBUG` | `false` |
| `APP_KEY` | Your generated Laravel key |
| `SESSION_DRIVER` | `file` |
| `CACHE_STORE` | `file` |
| `LOG_CHANNEL` | `stderr` |

Use the key generated earlier:

```bash
php artisan key:generate --show
```

Copy the generated key into Render's `APP_KEY` field.

Do not publish this key in your GitHub repository.

No external database is required for this Hello World exercise.

### Step 5. Deploy

Click:

**Deploy Web Service**

Render will:

1. Retrieve the source code from GitHub.
2. Build the Docker image using the Dockerfile.
3. Install the application dependencies.
4. Start the Laravel web server.
5. Provide a public HTTPS URL.

Wait for the deployment to finish successfully.

---

## 8. Verify the Live Application

Open the deployed application:

**https://laravel-hello.onrender.com/**

Expected output:

```text
Hello World Anjar from Laravel!
```

You have successfully deployed a Laravel application to the internet.

---

## 9. Troubleshooting Notes

| Problem | Possible Cause | Solution |
|---|---|---|
| `could not find driver` | Missing SQLite PHP extension | Install `php8.3-sqlite3` |
| `no such table: sessions` | Database-backed session configuration without a migrated database | Use `SESSION_DRIVER=file` |
| Application key missing | `APP_KEY` not configured | Generate a key and configure it in Render |
| Deployment fails | Docker build or application startup error | Inspect Render deployment logs |
| Application unavailable | Incorrect port or host binding | Bind to `0.0.0.0` and use Render's `PORT` variable |

---

## 10. Key Concepts Learned

This simple exercise introduces several important concepts in modern web application development.

| Concept | What You Learned |
|---|---|
| PHP | Server-side programming language |
| Laravel | PHP web application framework |
| Composer | Dependency management |
| Routing | Mapping HTTP requests to application responses |
| Git | Version control |
| GitHub | Remote source code repository |
| Docker | Application packaging and runtime environment |
| Render | Cloud application hosting |
| HTTPS | Secure communication with the deployed application |
| CI/CD | GitHub-connected deployment workflow |

### Understanding the Deployment Flow

```text
Developer
   |
   | Write PHP / Laravel Code
   v
Google Cloud Shell
   |
   | Git Commit & Push
   v
GitHub
   |
   | Repository Integration
   v
Render
   |
   | Docker Build
   v
Container Runtime
   |
   | HTTP Server
   v
Public Web Application
```

---

## 11. Suggested Next Exercises

Once the basic Hello World application works, try extending it.

| Exercise | Description |
|---|---|
| Exercise 1 | Change the Hello World message |
| Exercise 2 | Create `/about` and `/contact` routes |
| Exercise 3 | Return an HTML response |
| Exercise 4 | Create a Laravel Blade view |
| Exercise 5 | Create a simple form |
| Exercise 6 | Connect Laravel to SQLite |
| Exercise 7 | Build a simple CRUD application |
| Exercise 8 | Update GitHub and observe automatic redeployment |

---

## 12. Workshop Completion

You have completed the PHP + Laravel Hello World workshop.

You have experienced the complete application lifecycle:

**Develop → Version Control → Package → Deploy → Access**

The goal was not to build a complex application. It was to understand how a modern web application moves from a developer's environment to a publicly accessible service.

### Workshop Resources

- **Live Application:** https://laravel-hello.onrender.com/
- **GitHub Repository:** https://github.com/priandoyo/laravel-hello
- **Google Cloud Shell:** https://shell.cloud.google.com/
- **Laravel Documentation:** https://laravel.com/docs
- **Composer Documentation:** https://getcomposer.org/doc/
- **GitHub Documentation:** https://docs.github.com/
- **Docker Documentation:** https://docs.docker.com/
- **Render Documentation:** https://render.com/docs

---

*Workshop: PHP + Laravel Hello World*  
*Duration: 60 Minutes*  
*Development Environment: Google Cloud Shell*  
*Source Code: GitHub*  
*Deployment Platform: Render*
