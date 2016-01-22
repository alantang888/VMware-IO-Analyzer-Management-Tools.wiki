# Requirement
1. Install ActivePython 2.7 you can download at [here](http://www.activestate.com/activepython/downloads) (Or other Python 2.7 are OK.) on VMware I/O Analyzer
1. Install **requests** and **futures** Python package

    `/opt/ActivePython-2.7/bin/pip install requests futures`

# Config
* ioTestSchedulerSubmit.py:

  Edit **SERVER_PROFILE_REQUEST_LINK**, change 192.168.153.181:8000 to Django project web's URL and port. If the connection is over Internet, use HTTPS instead of HTTP is preferred.

* ioTestResultChecker.py:

  Edit **UPLOAD_JSON_RESULT_URL**, same as above.

  Edit **SERVER_NAME_IN_DB**, server name for this VMware I/O Analyzer. Need match with Django's server object name. Use for result record link to server object.