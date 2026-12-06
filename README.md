# Hotel Management System (Java + MySQL)

A console-based hotel management app with an Admin login and a Customer Portal.

## ▶ Run it in one click

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/jasheel-19/JAVA_project?quickstart=1)

Click the button, wait about a minute for the environment to build, and the app starts
by itself in the terminal at the bottom. Java 21, MySQL 8, the database schema and the
JDBC driver are all set up automatically.

- Default admin password is in `Admin.java`.
- To restart the app: `bash run.sh`
- GitHub gives free accounts a monthly Codespaces allowance; stop the Codespace when done.

## Run locally

1. Install JDK 17+ and MySQL, then run `schema.sql` in MySQL.
2. Set `DB_URL`, `DB_USER`, `DB_PASSWORD` if your MySQL login differs from the defaults
   in `HotelDAO.java` (`root` / empty password on `localhost:3306`).
3. `bash run.sh`
