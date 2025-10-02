# pip3 list : see what is installed in global denpendencies
# mkdir fastApi
# python3 -m venv .venv : setup venv
# source .venv/bin/activate : ###activate virtual environment####
# pip list : What is inside pip env
# deactivate : deactivate venv
# pip install fastapi "uvicorn[standard]" : install dependencies: 
# pip install "fastapi[standard]" : install fastapi[standard]
# pip install "passlib[bcrypt]" : install passlib
# pip install bcrypt==4.0.1 : alternative bcrypt passlib install
# pip install argon2_cffi : extend bcrypt password limit to greater than 72
# pip install "python-jose[cryptography]" : install jose
# pip install python-multipart : install multipart to submit forms to application, for token
# pip install sqlite (pysqlite3) : install sqllite
# pip install python-dotenv : install .env
# pip install sqlalchemy: Install SQLAchemy ORM in project:
# pip freeze > requirements.txt : create dependencies file
# openssl rand -hex 32 : generate a secret key
# brew list : check if sqllite installed for mac
# brew install sqlite : install if not already installed
# xattr -c todosapp.db : remove readonly db permission
# sqlite3 : run sqlite3
# .quit : stop sqlite3
# sqlite3 todosapp.db : start db
# .schema : check tables
# insert into todos(title, description, priority, complete) values ('Go to the store', 'Pick up eggs', 5, False);
# select * from todos;
# .mode column (markdown, box, table) : select column view
# delete from todos where id = 4; : delete element

# open fastAPI, create new file books.py
# [OPTION 1: run fastAPI ]  : uvicorn books:app --reload
uvicorn main:app --reload
# [OPTION 2: run fastAPI ] :  fastapi run books.py 
# [OPTION 3: run dav fastAPI ] : fastapi dev books.py
## uvicorn is the server

# http://127.0.0.1:8000/docs : open swagger api endpoints

# %20 : Space between path parameters
# casefold : lowercase

# Add todo:
# 1|Learn FastAPI|Because it's awesome|5|0|1
# 2|Learn FastAPI|Because it's awesome|5|0|1

# PostgreSQL 
## pip install psycopg2-binary :  install postgress connection
## https://www.pgadmin.org/download/pgadmin-4-macos/
# Commands:
## sudo mkdir -p /etc/paths.d &&
## echo /Applications/Postgres.app/Contents/Versions/latest/bin | sudo tee /etc/paths.d/postgresapp
## Password: password

"""
✅ Fix in pgAdmin 4
	1.	Right-click → Create → Database
In pgAdmin, when you create a database, the Template defaults to template1.
	2.	Change Template to template0
	•	In the Create Database dialog, go to the Definition tab.
	•	Find Template and set it to template0.
	•	Save.
This avoids the mismatch because template0 is a barebones template.
""" 