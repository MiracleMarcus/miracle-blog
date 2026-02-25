
---
# Miracle's Flask Blog

A personal blog built with **Flask**, featuring a content management system (CMS) for creating, editing, and deleting posts, a contact form, and responsive Bootstrap styling. Designed to showcase backend skills, database integration, and full-stack web development.

---
## Features

- **CRUD Posts:** Add, edit, and delete blog posts via a CMS interface.
- **Contact Form:** Users can send messages directly through the blog.
- **Database Integration:** Uses SQLite with SQLAlchemy ORM for data storage.
- **Responsive Design:** Styled with Bootstrap 5 for mobile-friendly layouts.
- **Secure Forms:** Implements Flask-WTF for validation and CSRF protection.
- **Rich Text Editing:** Blog content can be formatted using CKEditor.

---
## Installation

1. **Clone the repo:**
   ```bash
   git clone https://github.com/MiracleMarcus/miracle-blog.git
   cd miracle-blog
   ````

2. **Create and activate a virtual environment:**

   ```bash
   python -m venv venv
   source venv/bin/activate   # Linux/macOS
   venv\Scripts\activate      # Windows
   ```

3. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Run the app:**

   ```bash
   python main.py
   ```

5. **Open in browser:**
   Visit `http://127.0.0.1:5000/` to see the blog.

---

## Technologies Used

* Python 3
* Flask
* SQLAlchemy
* Flask-WTF
* CKEditor
* Bootstrap 5
* HTML, CSS, JavaScript

---
## License

This project is open-source and available under the MIT License.

---