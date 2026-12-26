# Viking Transport Project

The goal of this project is to design the visual identity, communication strategy, and full website for the (fictional) company **Viking Transport**.

---

## The Team (Group 1)

* **BAZIN** Clément
* **CHAMPEIL** Robin
* **COLOGON** Etienne
* **COSSÉ** Damien
* **GIGUERRE** Aurélien
* **MARÉCHAL** Nils
* **POIRIER** Nolan
* **SCHERRER** Ricky

---

## Technologies Used

```text
- Frontend: HTML5, CSS3, JavaScript
- Backend: PHP
- Database: Oracle
- Tools: Git, GitHub, VSCode, Discord, SQL Developer, Eclipse IDE
```

---

## Project Structure

The project is organized to separate source files from configuration:

```text
viking-transport/
│
├── config/                       # CONFIGURATION & DB CONNECTION
│   └── db.php                    # PDO connection to Oracle or MySQL (connection code only)
│
├── includes/                     # LAYOUT COMPONENTS
│   ├── header.php
│   └── footer.php
│
├── public/                       # STATIC ASSETS (Accessible by the browser)
│   ├── gif/
│   │   └── ...                   # ALL website design (a single file for the team)
│   ├── js/
│   │   └── ...                   # JS scripts
│   └── img/
│       └── ...                   # logos, icons, network maps...
│
├── src/                          # BUSINESS LOGIC & SQL QUERIES (No HTML here!)
│   ├── lignes_fonctions.php      # Functions: getLignes(), getHoraires(\$ligne), etc.
│   ├── reservation_fonctions.php # Functions: creerReservation(), annulerReservation(), etc.
│   └── auth_fonctions.php        # Functions: verifierIdentifiants(), inscrireClient()
│
├── frontend/                     # Where we will create as many pages as needed
│   ├── index.php                 # home page
│   ├── cgu.php                   # legal notice
│   ├── reserver.php              # booking form
│   ├── connexion.php             # login form
│   └── ...
│
└── .gitignore                    # File to exclude config/db.php (password security)
```

---
*Project completed as part of the Bachelor of Technology in Computer Science (BUT Informatique) at IUT Caen, Ifs campus (Semester 2).*
