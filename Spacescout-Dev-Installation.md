# Installation for Developers

This is our recommended installation for developers who wish to contribute to SpotSeeker or adapt it for their own purposes. The use of virtualenv is optional, but helps to keep your system Python installation tidy. 

## Prerequisites
* python 2.5 or greater
* git
* python-dev (for ubuntu) / x-code (for os x)
* pip (try easy_install pip if you don't have pip)
* virtualenv (try pip install virtualenv)
* lessc (node-less (try 'npm install -g less' for mac)(try 'apt-get install lessc' for ubuntu))
   * if you don't have npm on your mac, you can download homebrew, then do brew install npm

## Step-by-Step (after all of the prereqs have been installed)

1. Find somewhere in your file system that you want to install a dev build to and make a directory for it.

   ```
   $ mkdir spacescout
   $ cd spacescout
   ```

2. Clone the spacescout_builds repository and cd into it.

   ```
   $ git clone https://github.com/uw-it-aca/spacescout_builds.git
   $ cd spacescout_builds
   ```

3. Clone spotseeker_server, spacescout_web, and spacescout_admin into server_proj, web_proj, and admin_proj respectively.

   ```
   $ cd server_proj
   $ git clone https://github.com/uw-it-aca/spotseeker_server.git
   $ cd ../web_proj
   $ git clone https://github.com/uw-it-aca/spacescout_web.git
   $ cd ../admin_proj
   $ git clone https://github.com/uw-it-aca/spacescout_admin.git
   $ cd ..
   ```

4. In spacescout_builds, set up the virtualenv sand boxes for each app.

   ```
   $ virtualenv --no-site-packages server_proj
   $ virtualenv --no-site-packages web_proj
   $ virtualenv --no-site-packages admin_proj
   ```

5. In spacescout_builds, copy the local_settings.py config files into each app.

   ```
   $ cp configs/dev/admin_local_settings.py admin_proj/admin_proj/local_settings.py
   $ cp configs/dev/web_local_settings.py web_proj/web_proj/local_settings.py
   $ cp configs/dev/server_local_settings.py server_proj/server_proj/local_settings.py
   ```

6. From spacescout_builds, rename the sample.wsgi.py files.

   ```
   $ mv web_proj/web_proj/sample.wsgi.py web_proj/web_proj/wsgi.py
   $ mv server_proj/server_proj/sample.wsgi.py server_proj/server_proj/wsgi.py
   ```

7. Go into each app and install everything in the requirements.txt

   ```
   $ cd server_proj
   $ source bin/activate
   (server_proj)$ pip install -r spotseeker_server/requirements/requirements.txt
   (server_proj)$ deactivate
   $ cd ../admin_proj
   $ source bin/activate
   (admin_proj)$ pip install -r spacescout_admin/requirements.txt
   (admin_proj)$ deactivate
   $ cd ../web_proj
   $ source bin/activate
   (web_proj)$ pip install -r spacescout_web/base-requirements.txt
   (web_proj)$ deactivate
   $ cd ..
   ```

8. Set up the databases for each app. (Set up a username and password you will remember when using 'syncdb'. If 'migrate' fails or throws an 'unknown command' error for admin_proj or web_proj, just ignore it. This is expected.).

   ```
   $ cd server_proj
   $ source bin/activate
   (server_proj)$ python manage.py syncdb
   (server_proj)$ python manage.py migrate
   (server_proj)$ python manage.py loaddata fixtures/uw_spottypes.json
   (server_proj)$ deactivate
   $ cd ../admin_proj
   $ source bin/activate
   (admin_proj)$ python manage.py syncdb
   (admin_proj)$ python manage.py migrate
   (admin_proj)$ deactivate
   $ cd ../web_proj
   $ source bin/activate
   (web_proj)$ python manage.py syncdb
   (web_proj)$ python manage.py migrate
   (web_proj)$ deactivate
   $ cd ..
   ```

9. Now you need to specify where your server is running for your web and admin apps.

   ```
   $ vim web_proj/web_proj/local_settings.py
   ```
   Find the line that says "SS_WEB_SERVER_HOST = "http://127.0.0.1:8000"" and change it to SS_WEB_SERVER_HOST = "http://localhost:8000"

   ```
   $ vim admin_proj/admin_proj/local_settings.py
   ```
   Find the line that says "SS_WEB_SERVER_HOST = "http://127.0.0.1:8000"" and change it to SS_WEB_SERVER_HOST = "http://localhost:8000"

   Now, this means that you will always need to run your server_proj on port 8000.

10. Uncomment the form validation in the server app.

   ```
   $ vim server_proj/server_proj/local_settings.py
   ```
   Find the two lines for SPOTSEEKER_SPOT_FORM and SPOTSEEKER_SPOTEXTENDEDINFO_FORM and uncomment them.

11. Almost done! The last step is to run all of them on separate ports so that you can navigate to them in your browser. You will need to open up three different tabs or use a screen session (if you are familiar with it).

   * Server Tab
   ```
   $ cd spacescout/spacescout_builds/server_proj
   $ source bin/activate
   (server_proj)$ python manage.py runserver localhost:8000
   ```

   * Web Tab
   ```
   $ cd spacescout/spacescout_builds/web_proj
   $ source bin/activate
   (web_proj)$ python manage.py runserver localhost:8001
   ```

   * Admin Tab
   ```
   $ cd spacescout/spacescout_builds/admin_proj
   $ source bin/activate
   (admin_proj)$ python manage.py runserver localhost:8002
   ```

12. Yay. Now if you go to localhost:8001 and localhost:8002 in your browser, you should have a fresh dev installation of Spacescout!