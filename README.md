# Flask Inventory Management System

A web application for managing inventory, built with **Flask** and **MySQL**. It includes tools for managing products, categories, and users, along with authentication and an administrative dashboard.

> **Project status:** In development  
> **Contributors:** Open to contributions — see [Contributing](#contributing).

---

## ✨ Features

- User authentication and password recovery
- User and role management
- Product and category management
- Create, view, update, and delete products
- Administrative dashboard powered by Flask-Admin
- MySQL database integration through SQLAlchemy

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python 3 | Programming language |
| Flask | Web application framework |
| Flask-SQLAlchemy | Database integration |
| Flask-Admin | Administrative dashboard |
| MySQL | Relational database |
| `mysqlclient` | MySQL database driver |
| `passlib` | Password hashing |

## 📁 Project Structure

```text
.
├── admin/          # Administrative dashboard
├── controller/     # Application routes and controller logic
├── model/          # Database models
├── static/
│   └── css/        # Stylesheets
├── templates/      # HTML templates
├── app.py          # Application setup and main routes
├── config.py       # Application and database configuration
├── migrate.py      # Database schema or migration script
├── run.py          # Application entry point
└── README.md
```

##🚀 Getting Started
Prerequisites

Make sure you have the following installed:

   - Python 3
   - MySQL
   - Git

1. Clone the repository
bash

- git clone https://github.com/M4uroL/Flask-project.git
- cd Flask-project

2. Create a virtual environment

- Linux/macOS
- bash

- python3 -m venv .venv
- source .venv/bin/activate

- Windows PowerShell
- powershell

- py -m venv .venv
- .venv\Scripts\Activate.ps1

3. Install dependencies

- If the repository includes a requirements.txt file:
- bash

- pip install -r requirements.txt

- If it does not, install the dependencies required by the project and add them to a requirements.txt file so that other contributors can set up the project consistently.
4. Configure the database

  -  Create a MySQL database for the application.
  -  Update config.py with the database connection settings expected by the application.
  -  Keep passwords and other secrets out of committed files. Use environment variables or a local .env file, and make sure .env is excluded from version control.
  -  Set up or update the database schema using the project’s migration process.

  -  The exact configuration keys and database setup commands depend on the implementation in config.py, app.py, and migrate.py.

5. Run the application
- bash

- python run.py

- The local address and port are determined by the application configuration.
##🤝 Contributing

Contributors are welcome! You can help improve the project by fixing bugs, adding features, improving documentation, or suggesting ideas.

    Open an issue to report a bug or discuss a proposed change.
    Fork the repository and create a branch for your work.
    Make your changes and test them.
    Submit a pull request with a clear description of your changes.

Please keep contributions focused and include any relevant setup or testing notes.
##🗺️ Roadmap

Potential improvements include:

    Add a requirements.txt file with pinned dependency versions
    Document database setup and required configuration variables
    Add automated tests and instructions for running them
    Document the application’s routes, roles, and permissions
    Add deployment instructions

📄 License

No license is specified here. Add the project’s license information once one has been selected.
