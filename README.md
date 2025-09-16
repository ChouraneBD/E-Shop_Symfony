# E-Shop Symfony

A full-featured e-commerce platform built with Symfony framework.

## Features

- User registration and authentication
- Product catalog with categories
- Shopping cart functionality
- Order management
- Admin panel for product and user management
- Image upload and management
- Search functionality
- Email notifications
- JWT authentication
- Coupons system
- Responsive design with Bootstrap

## Technologies Used

- **Backend**: Symfony 6.x
- **Database**: Doctrine ORM with MySQL/PostgreSQL
- **Frontend**: Twig templates, Bootstrap 5, JavaScript
- **Authentication**: Symfony Security, JWT
- **File Upload**: Custom PictureService
- **Email**: Symfony Mailer
- **Testing**: PHPUnit
- **Deployment**: Docker

## Installation

### Prerequisites

- PHP 8.1 or higher
- Composer
- Node.js and npm (for assets)
- Docker and Docker Compose (optional)

### Setup

1. Clone the repository:
```bash
git clone https://github.com/yourusername/E-Shop_Symfony.git
cd E-Shop_Symfony
```

2. Install PHP dependencies:
```bash
composer install
```

3. Install JavaScript dependencies:
```bash
npm install
```

4. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your database credentials and other settings
```

5. Create database and run migrations:
```bash
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
```

6. Load fixtures (optional):
```bash
php bin/console doctrine:fixtures:load
```

7. Build assets:
```bash
npm run build
```

8. Start the development server:
```bash
php bin/console cache:clear
symfony server:start
```

### Docker Setup (Alternative)

```bash
docker-compose up -d
```

## Usage

- Access the application at `http://localhost:8000`
- Admin panel at `http://localhost:8000/admin`
- Create admin user or use fixtures data

## Project Structure

- `src/Controller/` - Application controllers
- `src/Entity/` - Doctrine entities
- `src/Form/` - Symfony forms
- `src/Service/` - Business logic services
- `templates/` - Twig templates
- `public/assets/` - Static assets (CSS, JS, images)
- `migrations/` - Database migrations
- `config/` - Symfony configuration

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests
5. Submit a pull request

## License

This project is licensed under the MIT License.
