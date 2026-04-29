Here's the rewritten README in clean GitHub format:

```markdown
# 🎨 Design Motives Website

> A modern, responsive WordPress website for **Design Motives** — a creative agency offering branding, interior design, printing, and advertising services.

---

## 🚀 About The Project

This WordPress-powered website showcases Design Motives' services, portfolio, and brand identity. It delivers a visually engaging, user-friendly experience for potential clients to explore offerings and get in touch.

The site prioritizes clean design, responsiveness, and easy content management through the WordPress CMS.

---

## ✨ Features

- 🎯 Modern and professional UI/UX
- 📱 Fully responsive — mobile, tablet, and desktop
- 🧩 Service showcase sections
- 🖼️ Portfolio / gallery display
- 📩 Contact forms for client inquiries
- ⚙️ Easy content management via WordPress dashboard
- 🔍 SEO-friendly structure

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| CMS | WordPress |
| Languages | PHP, HTML, CSS, JavaScript |
| Database | MySQL |
| Plugins | Elementor, Contact Form 7, Yoast SEO |
| Hosting | Apache / Nginx |

---

## 📦 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/design-motives.git
```

### 2. Set Up WordPress

- Install WordPress locally using [XAMPP](https://www.apachefriends.org/), [MAMP](https://www.mamp.info/), or [Local](https://localwp.com/)
- Copy project files into your WordPress root directory

### 3. Database Setup

- Create a new MySQL database
- Import the provided `.sql` file (if included)

### 4. Configure Environment

Update `wp-config.php` with your database credentials:

```php
define('DB_NAME', 'your_database_name');
define('DB_USER', 'your_username');
define('DB_PASSWORD', 'your_password');
define('DB_HOST', 'localhost');
```

### 5. Run the Project

Start your local server and visit:

```
http://localhost/design-motives
```

---

## 📁 Project Structure

```
design-motives/
├── wp-content/
│   ├── themes/
│   ├── plugins/
│   └── uploads/
├── wp-admin/
├── wp-includes/
└── wp-config.php
```

---

## 🎯 Objectives

- Showcase Design Motives' services and expertise
- Provide a strong online presence
- Enable easy content updates via CMS
- Improve client engagement and inquiries

---

## 🌐 Live Website

🔗 [designmotives.co.ke](https://designmotives.co.ke)

---

## 📞 Contact

| | |
|---|---|
| 📍 Location | Nairobi, Kenya |
| 📧 Email | *(update with official email)* |
| 📞 Phone | *(update if needed)* |

---

## 📄 License

*(Specify license — MIT or Proprietary)*

---

## 💡 Notes

> ⚠️ Before pushing to GitHub, make sure to:

- Add `wp-config.php` to `.gitignore` to protect sensitive credentials
- Avoid committing large media files from `wp-content/uploads/` unless necessary
- Replace all placeholder details (email, phone, license) before deployment

### Recommended `.gitignore` entries

```gitignore
wp-config.php
wp-content/uploads/
.DS_Store
node_modules/
```
```

