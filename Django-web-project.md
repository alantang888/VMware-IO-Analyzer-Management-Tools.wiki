# Requirement
1. ActivePython-2.7 (optional)
1. Python package
  1. Django (This project is develop on 1.9.1)
  1. pytz

---
# Init DB and start service
1. Copy ioTestMgt to server
  1. Change directory to `ioTestMgt`
1. Init DB
  1. Run `/opt/ActivePython-2.7/bin/python manage.py makemigrations server_profile`
  1. Run `/opt/ActivePython-2.7/bin/python manage.py migrate`
1. Create admin user for manage config
  1. Run `/opt/ActivePython-2.7/bin/python manage.py createsuperuser`
1. Start service
  1. Run `nohup /opt/ActivePython-2.7/bin/python manage.py runserver 0.0.0.0:8000 &`
  1. After that this service will run listen on all IP 8000 port

---
# Server object

---
# Test profile object

---
# View result

---
# Useful URL
1. /admin/
  - Modify config
1. /check_result/
  - Check result with chart
1. /check_active_profile_run_status/
  - Check profile has ran on last 2 hours
1. /server_profile/
  - Show all active server and active test profile (in JSON format). For ioTestSchedulerSubmit.py use
1. /result_upload/
  - Result upload URL. For ioTestResultChecker.py use.
1. /result_list/
  - List all test result. It may very large and spend time. Normally no use