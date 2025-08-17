# 📘 FixLog - Personal Tech Troubleshooting Knowledgebase

FixLog is a personal technical knowledgebase app where users can log problems they’ve encountered (e.g., bugs, setup issues, config problems) along with how they solved them. It’s like your personal Stack Overflow but private and searchable — great for developers, sysadmins, and support teams.

---

## 🚀 Features
- **User Authentication**: Register, login, logout
- **Problem Management (CRUD)**: Create, read, update, and delete issues
- **Search & Filter**: Search issues by keyword or tag, filter by category
- **Optional AI Summarizer**: Summarize long solutions into short versions using a local HuggingFace transformer
- **Mobile-Friendly UI**: Optimized for use on phones

---

## 🏗️ Tech Stack
- **Backend**: Django, Django REST Framework
- **Database**: SQLite (default), can be extended to PostgreSQL/MySQL
- **Authentication**: Token-based (JWT)
- **AI Support** (optional): HuggingFace Transformers

---

## ⚙️ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/Kelvyn2012/fix_log.git
cd fix_log
```

### 2. Create Virtual Environment & Install Dependencies
```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Run Migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 4. Create Superuser
```bash
python manage.py createsuperuser
```

### 5. Run the Server
```bash
python manage.py runserver
```
Now visit: `http://127.0.0.1:8000/api/`

---

## 📡 API Endpoints

### Auth
- `POST /api/register/` → Register new user
- `POST /api/login/` → Login and receive token

### Issues
- `GET /api/issues/` → List all issues
- `POST /api/issues/` → Create new issue
- `GET /api/issues/<id>/` → Retrieve issue details
- `PUT /api/issues/<id>/` → Update issue
- `DELETE /api/issues/<id>/` → Delete issue
- `GET /api/issues/search/` → Search & filter issues

### Summarizer (Optional)
- `POST /api/summarize/` → Generate solution summary

---

## 🗄️ Database Models

### Issue
- `user`: ForeignKey(User)
- `title`: CharField
- `category`: CharField
- `tags`: CharField
- `description`: TextField
- `solution`: TextField
- `summary`: TextField (optional, AI generated)
- `created_at`: DateTime
- `updated_at`: DateTime

---

## ✅ Commit Convention
Use meaningful commit messages:
- `feat: add issue model`
- `fix: resolve auth bug`
- `docs: update README`
- `test: add tests for issue endpoints`

---

## 📝 Roadmap
- [x] Set up Django project
- [x] Add models & CRUD endpoints
- [ ] Implement search/filter functionality
- [ ] Integrate AI summarizer
- [ ] Add tests & API documentation
- [ ] Deploy to cloud (Heroku/Render)

---

## 👤 Author
**Kelvin Udufo**  
GitHub: [@Kelvyn2012](https://github.com/Kelvyn2012)  
LinkedIn: [Kelvin Udufo](https://www.linkedin.com/in/kelvin-udufo)
