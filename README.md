# 📧 Django Email Sender

A simple Django web application that allows users to send emails using Gmail SMTP. This project demonstrates how to configure Django's email backend with Gmail App Password authentication and send emails through a user-friendly web interface.

---

## 🚀 Features

- Send emails using Gmail SMTP
- Simple HTML form for entering recipient email
- Secure authentication using Gmail App Password
- Environment variable support with `python-decouple`
- Easy-to-understand Django project structure

---

## 🛠️ Technologies Used

- Python 3
- Django
- HTML5
- Gmail SMTP
- python-decouple

---

## 📁 Project Structure

```
Django_Email_Sender/
│
├── email_app/
│   ├── migrations/
│   ├── views.py
│   ├── urls.py
│   ├── models.py
│   ├── admin.py
│   └── apps.py
│
├── email_project/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── templates/
│   └── send_email.html
│
├── .env.example
├── .gitignore
├── manage.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Django_Email_Sender.git
cd Django_Email_Sender
```

### 2. Create a Virtual Environment

```bash
python -m venv virtual
```

### 3. Activate the Virtual Environment

**Windows**

```bash
virtual\Scripts\activate
```

**Linux/macOS**

```bash
source virtual/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔐 Configure Environment Variables

Create a `.env` file in the project root.

Example:

```env
EMAIL_HOST_USER=your_email@gmail.com
EMAIL_HOST_PASSWORD=your_16_character_app_password
```

---

## 📧 Gmail SMTP Configuration

Update your `settings.py`:

```python
from decouple import config

EMAIL_BACKEND = "django.core.mail.backends.smtp.EmailBackend"
EMAIL_HOST = "smtp.gmail.com"
EMAIL_PORT = 587
EMAIL_USE_TLS = True

EMAIL_HOST_USER = config("EMAIL_HOST_USER")
EMAIL_HOST_PASSWORD = config("EMAIL_HOST_PASSWORD")

DEFAULT_FROM_EMAIL = EMAIL_HOST_USER
```

---

## ▶️ Run the Project

Apply migrations:

```bash
python manage.py migrate
```

Start the development server:

```bash
python manage.py runserver
```

Open your browser and visit:

```
http://127.0.0.1:8000/
```




---

## 📸 Output

- Enter the recipient's email address.
- Click **Send Email**.
- A test email is delivered successfully to the recipient.

---

## 🔮 Future Enhancements

- Email attachments
- HTML email templates
- Multiple recipients
- User authentication
- Email history
- Asynchronous email sending using Celery
- Form validation and improved UI

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a Pull Request.

---

## 👨‍💻 Author

**Srinayana Peddapalli**


