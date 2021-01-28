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