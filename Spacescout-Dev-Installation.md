This way of getting up and running is no longer supported. If you're just looking to quickly try it out, take a look athttps://github.com/uw-it-aca/scout-vagrant.

# Installation for Developers

This is our recommended installation for developers who wish to contribute to SpotSeeker or adapt it for their own purposes. The use of virtualenv is optional, but helps to keep your system Python installation tidy. 

## Prerequisites
* python 2.5 or greater
* git
* python-dev (for ubuntu) / x-code (for os x)
* pip (try easy_install pip if you don't have pip)
* virtualenv (try pip install virtualenv)
* apt-get install libldap2-dev, libssl-dev, libsasl2-dev
* apt-get install nodejs
* lessc (npm install -g less')
   * if you don't have npm, consider using nodeenv!

## Step-by-Step (after all of the prereqs have been installed)

1. Find somewhere in your file system that you want to install a dev build to and make a directory for it.

   ```
   mkdir spacescout
   cd spacescout
   ```

2. Clone the spacescout_builds repository and cd into it.

   ```
   git clone https://github.com/uw-it-aca/spacescout_builds.git
   cd spacescout_builds
   ```

3. Clone spotseeker_server, spacescout_web, and spacescout_admin into server_proj, web_proj, and admin_proj respectively.

   ```
   cd server_proj
   git clone https://github.com/uw-it-aca/spotseeker_server.git
   cd ../web_proj
   git clone https://github.com/uw-it-aca/spacescout_web.git
   cd ../admin_proj
   git clone https://github.com/uw-it-aca/spacescout_admin.git
   cd ..
   ```

4. In spacescout_builds, set up the virtualenv sand boxes for each app.

   ```
   virtualenv --no-site-packages server_proj
   virtualenv --no-site-packages web_proj
   virtualenv --no-site-packages admin_proj
   ```

5. In spacescout_builds, copy the local_settings.py config files into each app.

   ```
   cp configs/dev/admin_local_settings.py admin_proj/admin_proj/local_settings.py
   cp configs/dev/web_local_settings.py web_proj/web_proj/local_settings.py
   cp configs/dev/server_local_settings.py server_proj/server_proj/local_settings.py
   ```

6. Now you need to specify where your server is running for your web and admin apps.

   ```
   vim web_proj/web_proj/local_settings.py
   ```
   Find the line that says "SS_WEB_SERVER_HOST = "http://127.0.0.1:8000"" and change it to SS_WEB_SERVER_HOST = "http://localhost:8000"

   ```
   vim admin_proj/admin_proj/local_settings.py
   ```
   Find the line that says "SS_WEB_SERVER_HOST = "http://127.0.0.1:8000"" and change it to SS_WEB_SERVER_HOST = "http://localhost:8000"

   Now, this means that you will always need to run your server_proj on port 8000.

7. Uncomment the form validation in the server app.

   ```
   vim server_proj/server_proj/local_settings.py
   ```
   Find the two lines for SPOTSEEKER_SPOT_FORM and SPOTSEEKER_SPOTEXTENDEDINFO_FORM and uncomment them.
   
8. Make sure you set the SECRET_KEY in each local_settings.py file:

	```
	# Make this unique, and don't share it with anybody
	SECRET_KEY = '<some long random string of chars here>'
	```
	Here's a python snippet that will generate one for you:
	```
	import random
	print "".join([random.choice("abcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*(-_=+)") for i in range(50)])
	```
	
8. From spacescout_builds, rename the sample.wsgi.py files.

   ```
   cp web_proj/web_proj/sample.wsgi.py web_proj/web_proj/wsgi.py
   cp server_proj/server_proj/sample.wsgi.py server_proj/server_proj/wsgi.py
   ```

9. Go into each app and install everything in the requirements.txt

   ```
   cd server_proj
   source bin/activate
   pip install -r spotseeker_server/requirements/requirements.txt
   deactivate
   cd ../admin_proj
   source bin/activate
   pip install -r spacescout_admin/requirements.txt
   deactivate
   cd ../web_proj
   source bin/activate
   pip install -r spacescout_web/base-requirements.txt
   deactivate
   cd ..
   ```
   **Note: If on a Mac and you see an error regarding PIL use these two commands to install PIL:

           xcode-select --install

           pip install PIL --allow-external PIL --allow-unverified PIL

10. Set up the databases for each app. (Set up a username and password you will remember when using 'syncdb'. If 'migrate' fails or throws an 'unknown command' error for admin_proj or web_proj, just ignore it. This is expected.).

   ```
   cd server_proj
   source bin/activate
   python manage.py syncdb
   python manage.py migrate
   python manage.py loaddata fixtures/uw_spottypes.json
   deactivate
   cd ../admin_proj
   source bin/activate
   python manage.py syncdb
   python manage.py migrate
   deactivate
   cd ../web_proj
   source bin/activate
   python manage.py syncdb
   deactivate
   cd ..
   ```

11. Almost done! The last step is to run all of them on separate ports so that you can navigate to them in your browser. You will need to open up three different tabs or use a screen session (if you are familiar with it).

   * Server Tab
   ```
   cd spacescout/spacescout_builds/server_proj
   source bin/activate
   python manage.py runserver localhost:8000
   ```

   * Web Tab
   ```
   cd spacescout/spacescout_builds/web_proj
   source bin/activate
   python manage.py runserver localhost:8001
   ```

   * Admin Tab
   ```
   cd spacescout/spacescout_builds/admin_proj
   source bin/activate
   python manage.py runserver localhost:8002
   ```

12. Yay. Now if you go to localhost:8001 and localhost:8002 in your browser, you should have a fresh dev installation of Spacescout!

Note: If you want to access server admin via the web you need to run the server by REMOTE_USER=yourusernamehere python manage.py runserver localhost:8000
