

At first you have to clone the git reprository in your directory:
```
git clone https://github.com/MichiBeutler/Instagram-Clone.git
```

Django uses Python so you have to install this first if its not already installed.

Download Python for Windows: [Download](https://www.python.org/downloads/windows/)

Download Python for Mac OS X: [Download](https://www.python.org/downloads/mac-osx/)

Download Python for Linux: `$ sudo apt-get install python`


If Django 2.1 is not installed or not the correct version you can install it by using `pip install django`

Maybe you also have to install Pillow by using `pip install pillow`

For easy installation you can run the install script after you installed [Python 3](https://www.python.org) and [Django 2.1](https://www.djangoproject.com/).

```
# Windows
install.cmd

# Linux
install.sh
```
![Install Script Screenshot](https://github.com/MichiBeutler/Instagram-Clone/blob/master/sreenshots/install.cmd.jpg)

The script creates the database and the needed tables. After you have to create a superuser for accessing the admin site. The install script creates one for you.

Just type your username, email and password when asked and the server starts after that.

After installing you can access [http://localhost:8000/admin/](http://localhost:8000/admin/) and add at least one location to the dataset. Just log in with your created superuser and navigate to locations and press add. Now its up to you what your first location will be called like. Keep in mind that your location must also provide a slug. This is just your locationname with no spaces and small charakters.

Now you can use this app by navigate to [http://localhost:8000/](http://localhost:8000/) and use this app.