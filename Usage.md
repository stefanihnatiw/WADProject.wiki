To run the flask server you need to set 2 variables first.  
  
Powershell option:  
`$Env:FLASK_ENV = "development"`  
`$Env:FLASK_APP = "server.py"`    
   
Cmd option:  
`set FLASK_ENV=development`  
`set FLASK_APP=server.py`  
  
And finally to run the server:  
`flask run`  
  
[IMOR Project Code](https://github.com/stefanihnatiw/WADProject/tree/main/flask-python)