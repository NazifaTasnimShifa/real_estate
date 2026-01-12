<p align="center">
  <h1 align="center">🏠 Real Estate Property Management System</h1>
  <p align="center">
    A modern, feature-rich web application for real estate property listings, agent management, and property search.
    <br />
    Built with Laravel PHP Framework
    <br />
    <br />
    <a href="#features">Features</a>
    ·
    <a href="#installation">Installation</a>
    ·
    <a href="#usage">Usage</a>
    ·
    <a href="#screenshots">Screenshots</a>
  </p>
</p>

---

## ✨ Features

### 🏡 Property Management
- **Property Listings** - Browse, search, and filter properties by location, price, type, and more
- **Property Details** - View comprehensive property information including images, features, and agent contact
- **Image Gallery** - Multiple images per property with gallery view
- **Property Types** - Support for sale, rent, and various property categories

### 👥 User Management
- **Multi-Role System** - Admin, Agent, and User roles with different permissions
- **Agent Profiles** - Dedicated agent pages with listings and contact information
- **User Dashboard** - Personal dashboard for managing favorites and inquiries

### 📝 Content Management
- **Blog System** - Publish real estate news, tips, and market updates
- **Categories & Tags** - Organize content with categories and tags
- **Comments** - User engagement through comments on blog posts

### 🔧 Admin Panel
- **Dashboard Analytics** - Overview of properties, users, and activities
- **CRUD Operations** - Full control over properties, users, posts, and settings
- **Media Management** - Upload and manage images and galleries
- **Site Settings** - Customize site appearance and configuration

### 🎨 Frontend Features
- **Responsive Design** - Mobile-friendly interface using Materialize CSS
- **Advanced Search** - Filter properties by multiple criteria
- **Contact Forms** - Inquiry forms for properties and general contact
- **Social Integration** - Social media links and sharing options

---

## 🛠️ Technology Stack

| Component | Technology |
|-----------|------------|
| **Backend** | Laravel 5.6 (PHP Framework) |
| **Frontend** | Blade Templates, Materialize CSS |
| **Database** | MySQL |
| **Image Processing** | Intervention Image |
| **Notifications** | Laravel Toastr |
| **Authentication** | Laravel Auth |

---

## 📋 Requirements

- PHP >= 7.1.3
- Composer
- MySQL 5.7+
- Node.js & NPM
- Apache/Nginx web server

---

## 🚀 Installation

### Step 1: Clone the Repository
```bash
git clone https://github.com/nazifatasnimshifa/real_estate.git
cd real_estate
```

### Step 2: Install Dependencies
```bash
# Install PHP dependencies
composer install

# Install Node dependencies
npm install
```

### Step 3: Environment Configuration
```bash
# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate
```

### Step 4: Database Setup
1. Create a MySQL database named `real_estate`
2. Update `.env` file with your database credentials:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=real_estate
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

### Step 5: Run Migrations & Seeders
```bash
php artisan migrate --seed
```

### Step 6: Storage Link
```bash
php artisan storage:link
```

### Step 7: Start Development Server
```bash
php artisan serve
```

Visit `http://localhost:8000` in your browser.

---

## 🔐 Default Login Credentials

### 👨‍💼 Admin Account
| Field | Value |
|-------|-------|
| Email | `admin@mail.com` |
| Password | `codeastro.com` |

### 🏢 Agent Account
| Field | Value |
|-------|-------|
| Email | `agent@mail.com` |
| Password | `codeastro.com` |

### 👤 User Account
| Field | Value |
|-------|-------|
| Email | `user@mail.com` |
| Password | `codeastro.com` |

---

## 📁 Project Structure

```
real_estate/
├── app/                    # Application logic
│   ├── Http/
│   │   ├── Controllers/    # Controllers (Admin, User, Frontend)
│   │   └── Middleware/     # Custom middleware
│   ├── Mail/               # Email classes
│   └── Providers/          # Service providers
├── config/                 # Configuration files
├── database/
│   ├── migrations/         # Database migrations
│   └── seeds/              # Database seeders
├── public/                 # Public assets
│   ├── backend/            # Admin panel assets
│   └── frontend/           # Frontend assets
├── resources/
│   ├── views/              # Blade templates
│   │   ├── admin/          # Admin views
│   │   ├── frontend/       # Frontend views
│   │   └── pages/          # Page views
│   └── lang/               # Language files
├── routes/                 # Route definitions
└── storage/                # Storage files
```

---

## 🔧 Configuration

### Mail Configuration
Update `.env` for email functionality:
```env
MAIL_DRIVER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_app_password
MAIL_ENCRYPTION=tls
```

### File Storage
The application uses Laravel's storage system. Ensure the storage link is created:
```bash
php artisan storage:link
```

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👩‍💻 Author

<p align="center">
  <strong>Nazifa Tasnim Shifa</strong>
  <br />
  <a href="mailto:nazifatasnimshifa@gmail.com">📧 nazifatasnimshifa@gmail.com</a>
  <br />
  <a href="https://github.com/nazifatasnimshifa">🔗 GitHub Profile</a>
</p>

---

<p align="center">
  <strong>© 2026 Nazifa Tasnim Shifa. All rights reserved.</strong>
  <br />
  Made with ❤️ in Bangladesh
</p>
