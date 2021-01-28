**I.** Firstly, you need to have Python 3.x installed (3.6 or 3.7 is recommended). Secondly, if you want to create a virtual environment in the `flask-python` folder from scratch, the following steps are encouraged (in CMD, for example):  
1. `pip install virtualenv`  
2. `virtualenv venv` (_venv_ is the name of the folder, you can change it however you like)  
3. `venv\\Scripts\\activate` (this will activate the local virtual environment, so the changes made here are not for the whole Python installation)  
4. `pip install -r requirements.txt`  
  
***

**II.** To run the flask server you need to set a variable first, by running one option out of the following in the `flask-python` folder, where `server.py` can be found.  
  
* Powershell (Windows) option: `$Env:FLASK_APP = "server.py"`
* CMD (Windows) option: `set FLASK_APP=server`
* UNIX (Linux, Mac): `export FLASK_APP=server`

In case you need debugging or see changes in real-time, another variable can be set that tells Flask the server is in **development** mode. The syntax is the same as above, but the variable name is `FLASK_ENV` and the value is `development`...

***

**III.** And finally to run the server:  
`flask run`  
  
***

**IV.** After running the server, you can access it by entering `localhost:5000/` in your browser.
  
***

[IMOR Project Code](https://github.com/stefanihnatiw/WADProject/tree/main/flask-python)