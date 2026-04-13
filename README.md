VS CODE PROJECT SETUP: 

Step 1: Download node.js in "https://nodejs.org/en/download"

Step 2: Install node.js

--------------------------------------------------------------------------------------------

DATABASE SETUP:
Step 1: Install PostgreSQL

Step 2: Create Database for Sanidad system named "sanitary_permits_db"

Step 3: Create User account for sanidad database:
a. Choose database
b. Right click then choose Query Tool
c. Type in SQL "CREATE USER rhu WITH PASSWORD 'password';"
d. Run query

Step 4: Grant connection for your database:
a.  Type in  SQL "GRANT CONNECT ON DATABASE sanitary_permits_db TO rhu;"
b. RUN

Step 5: Grant access to tables:
a. Tpe in SQL "GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO rhu;"
b. Run

Step 6: Grant Usage:
a. Type in SQL "GRANT USAGE, CREATE ON SCHEMA public TO rhu;"
b. Run

step 7: Grant all Sequences:
a. type in SQL "GRANT ALL ON ALL SEQUENCES IN SCHEMA public TO rhu;"
b. Run

step 8: Grant Privileges
a. Type in SQL "ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO rhu;"
b. Run

Step 9: Test:
a. Type in SQL 
"
SET ROLE rhu;
SELECT * FROM public.owners;
"
b. Run, I the table appeared then congratulations, if not traceback the steps to find the mistake.

--------------------------------------------------------------------------------------------

Triggering DB Initiation:

Step 1: Open Notepad and paste this
"
@echo off
cd /d %USERPROFILE%\Desktop\sanidad
npm start
pause
"

Step 2: Save the Note file into ".bat" and rename
