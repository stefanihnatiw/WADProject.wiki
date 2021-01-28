Firstly, you need to have Python 3.x installed (3.6 or 3.7 is recommended). Secondly, if you want to create a virtual environment in the `flask-python` folder from scratch, the following steps are encouraged (in CMD, for example):  
1. `pip install virtualenv`  
2. `virtualenv venv` (_venv_ is the name of the folder, you can change it however you like)  
3. `venv\\Scripts\\activate` (this will activate the local virtual environment, so the changes made here are not for the whole Python installation)  
4. `pip install -r requirements.txt`  
  
To run the flask server you need to set 2 variables first, by running one option out of the following in the `flask-python` folder, where `server.py` can be found.  
  
Powershell option:  
`$Env:FLASK_ENV = "development"`  
`$Env:FLASK_APP = "server.py"`    
   
Cmd option:  
`set FLASK_ENV=development`  
`set FLASK_APP=server.py`  
  
And finally to run the server:  
`flask run`  
  
After running the server, you can access it by entering `localhost:5000/` in your browser.
  
[IMOR Project Code](https://github.com/stefanihnatiw/WADProject/tree/main/flask-python)