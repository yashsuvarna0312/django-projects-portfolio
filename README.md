# Django Projects Portfolio

A portfolio collection of Django practice projects covering authentication, database-backed CRUD workflows, forms, and profile management.

## Projects

| Project | What it demonstrates |
|---|---|
| `contact-management` | Contact form submissions with create, list, edit, and delete operations using Django ORM |
| `employee-management` | Employee registration using a Django ModelForm and employee listing |
| `login-authentication` | Django authentication, login/logout, and a login-protected dashboard |
| `user-profile-directory` | Django model-backed user profile listing |

## Tech Stack

- Python
- Django
- SQLite (development database)
- HTML
- Bootstrap (where included in the original templates)

## Repository Structure

```text
django-projects-portfolio/
├── projects/
│   ├── contact-management/
│   ├── employee-management/
│   ├── login-authentication/
│   └── user-profile-directory/
├── .gitignore
└── README.md
```

## Run a Project

Each folder under `projects/` is a separate Django project and has its own `manage.py`.

1. Install Python 3 and create/activate a virtual environment.
2. Install Django: `pip install django`.
3. Move into one project folder, for example `projects/contact-management`.
4. Run migrations: `python manage.py migrate`.
5. Start the development server: `python manage.py runserver`.
6. Open the local URL shown in the terminal.

Repeat these steps separately for another project. Do not run all four projects from the repository root.

## Important Notes

- Duplicate copies of the contact, employee, and profile exercises from the two uploaded archives have been consolidated; one source copy of each is included.
- Generated SQLite databases, Python cache files, and compiled bytecode have been excluded.
- These are learning projects based on the uploaded source code. Review and test each workflow locally before presenting it as a completed production-ready application.
- The included Django settings are for local development only. Do not deploy them publicly without reviewing `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, database configuration, and security settings.
- The projects have been organised, but have not been fully tested end-to-end.
