# flask_day4
저한테..왜그러세요.....결국다해결하긴했습니다..
 File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 2213, in __call__
    return self.wsgi_app(environ, start_response)
           ~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 2193, in wsgi_app
    response = self.handle_exception(e)
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 2190, in wsgi_app
    response = self.full_dispatch_request()
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 1486, in full_dispatch_request
    rv = self.handle_user_exception(e)
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 1484, in full_dispatch_request
    rv = self.dispatch_request()
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 1469, in dispatch_request
    return self.ensure_sync(self.view_functions[rule.endpoint])(**view_args)
           ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/flask_challenge_4/posts_routes.py", line 15, in posts
    cursor = mysql.connection.cursor()
             ^^^^^^^^^^^^^^^^^^^^^^^
AttributeError: 'NoneType' object has no attribute 'cursor'
127.0.0.1 - - [25/Sep/2025 22:45:16] "POST /posts HTTP/1.1" 308 -
127.0.0.1 - - [25/Sep/2025 22:45:16] "POST /posts/ HTTP/1.1" 500 -
Traceback (most recent call last):
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 2213, in __call__
    return self.wsgi_app(environ, start_response)
           ~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 2193, in wsgi_app
    response = self.handle_exception(e)
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 2190, in wsgi_app
    response = self.full_dispatch_request()
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 1486, in full_dispatch_request
    rv = self.handle_user_exception(e)
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 1484, in full_dispatch_request
    rv = self.dispatch_request()
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 1469, in dispatch_request
    return self.ensure_sync(self.view_functions[rule.endpoint])(**view_args)
           ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/flask_challenge_4/posts_routes.py", line 15, in posts
    cursor = mysql.connection.cursor()
             ^^^^^^^^^^^^^^^^^^^^^^^
AttributeError: 'NoneType' object has no attribute 'cursor'
 * Detected change in '/Users/lukascruise/Desktop/github.com/Lukascruise/flask/flask_challenge_4/app.py', reloading
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: 744-076-671
 * Detected change in '/Users/lukascruise/Desktop/github.com/Lukascruise/flask/flask_challenge_4/app.py', reloading
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: 744-076-671
^C%                                                                        
(venv) lukascruise@choejaeheung-ui-MacBookPro flask_challenge_4 % python ap
p.py
 * Serving Flask app 'app'
 * Debug mode: on
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on http://127.0.0.1:5000
Press CTRL+C to quit
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: 744-076-671
127.0.0.1 - - [25/Sep/2025 22:53:51] "GET / HTTP/1.1" 200 -
127.0.0.1 - - [25/Sep/2025 22:53:51] "GET /posts HTTP/1.1" 308 -
127.0.0.1 - - [25/Sep/2025 22:53:51] "GET /posts/ HTTP/1.1" 500 -
Traceback (most recent call last):
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 2213, in __call__
    return self.wsgi_app(environ, start_response)
           ~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 2193, in wsgi_app
    response = self.handle_exception(e)
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 2190, in wsgi_app
    response = self.full_dispatch_request()
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 1486, in full_dispatch_request
    rv = self.handle_user_exception(e)
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 1484, in full_dispatch_request
    rv = self.dispatch_request()
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 1469, in dispatch_request
    return self.ensure_sync(self.view_functions[rule.endpoint])(**view_args)
           ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/flask_challenge_4/posts_routes.py", line 15, in posts
    cursor = mysql.connection.cursor()
             ^^^^^^^^^^^^^^^^^^^^^^^
AttributeError: 'NoneType' object has no attribute 'cursor'
127.0.0.1 - - [25/Sep/2025 22:53:53] "POST /posts HTTP/1.1" 308 -
127.0.0.1 - - [25/Sep/2025 22:53:53] "POST /posts/ HTTP/1.1" 500 -
Traceback (most recent call last):
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 2213, in __call__
    return self.wsgi_app(environ, start_response)
           ~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 2193, in wsgi_app
    response = self.handle_exception(e)
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 2190, in wsgi_app
    response = self.full_dispatch_request()
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 1486, in full_dispatch_request
    rv = self.handle_user_exception(e)
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 1484, in full_dispatch_request
    rv = self.dispatch_request()
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/venv/lib/python3.13/site-packages/flask/app.py", line 1469, in dispatch_request
    return self.ensure_sync(self.view_functions[rule.endpoint])(**view_args)
           ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^
  File "/Users/lukascruise/Desktop/github.com/Lukascruise/flask/flask_challenge_4/posts_routes.py", line 15, in posts
    cursor = mysql.connection.cursor()
             ^^^^^^^^^^^^^^^^^^^^^^^
AttributeError: 'NoneType' object has no attribute 'cursor'
 * Detected change in '/Users/lukascruise/Desktop/github.com/Lukascruise/flask/flask_challenge_4/app.py', reloading
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: 744-076-671
^C%                                                                        
(venv) lukascruise@choejaeheung-ui-MacBookPro flask_challenge_4 %