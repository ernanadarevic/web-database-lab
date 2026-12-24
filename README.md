# Web Server and Database Lab

**Goal:** Build a simple database-driven web page and identify its security weaknesses.

**Tools:** Kali Linux, lighttpd, PHP, MariaDB, SQL

## Setting Up the Services
Installed and started lighttpd and MariaDB.

<img width="732" height="417" alt="Screenshot 2026-12-24 at 5 56 43 PM" src="https://github.com/user-attachments/assets/8ee8e5a8-5385-4dbd-9cc5-6491c989a1bd" />

<img width="724" height="461" alt="Screenshot 2026-12-24 at 5 57 04 PM" src="https://github.com/user-attachments/assets/300ebcfc-a164-435f-84cd-cca58d1e2300" />

<img width="734" height="422" alt="Screenshot 2026-12-24 at 5 58 21 PM" src="https://github.com/user-attachments/assets/2fd94ec9-a1ed-4330-b4ad-6f1ef0d88620" />






<img width="728" height="412" alt="Screenshot 2026-12-24 at 5 59 59 PM" src="https://github.com/user-attachments/assets/f51abc0b-2378-4b33-aca6-4e23ad606765" />

*lighttpd running on Kali Linux.*

## Creating the Database
Created an accounts table and added mock data.

<img width="719" height="419" alt="Screenshot 2026-12-24 at 6 02 15 PM" src="https://github.com/user-attachments/assets/ef43acf4-0206-45d9-8b87-bd71895f6217" />

*SQL query showing the three test accounts.*

## Connecting It With PHP
Wrote a PHP script that reads the accounts from the database and displays them.






<img width="633" height="414" alt="Screenshot 2026-12-24 at 6 03 21 PM" src="https://github.com/user-attachments/assets/0ba3b691-0601-4db2-b205-dfb6090c125e" />













*PHP script that queries the accounts table.*









<img width="669" height="411" alt="Screenshot 2026-12-24 at 6 04 18 PM" src="https://github.com/user-attachments/assets/91607fb4-1d95-420a-974b-7d0232f49c96" />








*The database results displayed in the browser.*

## Problem I Solved
The PHP connection had trouble with the root user's authentication method. I created a separate database user and updated the script.

## Security Weaknesses
- Database credentials were hardcoded in the PHP file
- Adding user input without validation could allow SQL injection
- Services or accounts with more permissions than needed add risk

A real environment would need protected credentials, least privilege, input validation and prepared statements.
