The Application Requires Python 3.6 or greater and an Installed MongoDB Server.
For a quick test, and when you are not familiar with Python Environments, I recommend using the [[Docker]] version

# Steps
- [[Download Code]]
- Create Python Environment (You need to be in the Code directory)
   - _python3.6 -m venv ENV_
- Change into Environment
   - _source ENV/bin/activate_
- Install requirements (just one time and after updates needed)
   - _pip install -r requirements.txt_
- Copy and Update example config
   - _cp ./application/config.example ./application/config.py_
- Start a (testing) [[Frontend]]
   - _flask run --host 0.0.0.0 --port 8080_
   - This will bind the [[Frontend]] to port 8080 on all network interfaces of the Server. Please refer to the [[Frontend]] Documentation from there.



