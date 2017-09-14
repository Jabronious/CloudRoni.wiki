**Step 1:** Go to settings.py

**Step 2:** Make sure are the only things not commented for Email Configuration
EMAIL_HOST = 'localhost'
EMAIL_PORT = 1025

**Step 3:** run `python -m smtpd -n -c DebuggingServer localhost:1025` in your console

**Step 4:** Send email through app and it can be viewed in console.