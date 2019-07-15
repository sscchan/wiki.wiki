# Introduction
This wiki outlines the project setup for a project with a Python Flask microservice framework and static asset serving

# Setup
1. Create and navigate to a new directory, and run `git init` to initialize a git repo
2. Create a python virtual environment `python3 -m venv venv`
3. Activate the new environment `. venv/bin/activate`
4. Install flask `pip install -U flask`
5. Install flask-cors `pip install -U flask-cors`
6. Create the `requirements.txt` package dependency configuration `pip freeze > requirements`
7. Create the following python file: main.py
```
import uuid

from flask import Flask, abort, request
from flask_cors import CORS


app = Flask(__name__, static_folder="static", static_url_path='')  
CORS(app)

@app.route('/')
def hello_world():
    return 'Hello, World!'

# Examples 
@app.route('/user/<string:user_id>', methods=["GET","POST"])
def get_user(user_id):
    # Request JSON Payload
    print(request.json)
    # Request Query String Payload
    print(request.args
    return database_dao.get_user(user_id)
```
8. Run the flask server with ```export FLASK_APP=main.py; flask run```

