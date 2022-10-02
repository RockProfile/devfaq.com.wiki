Setting up a development environment is fairly simple providing you have the correct tools. This article assumes that development is being carried out on a Windows machine.

Software required:

* Docker Desktop
* PyCharm

## Docker Desktop

It is beyond the scope of this article to teach you how to install Docker Desktop, instead there are a myriad of tutorials on how to do so, however the installation is quite straight forward.

Simply download the latest [Docker Desktop](https://www.docker.com/products/docker-desktop/) for your operating system and follow the instructions.

## PyCharm

I will assume that you have already cloned the repository and opened PyCharm.

### Create a docker Python Environment

* Open File > Settings (CTRL + ALT + S) and search for Python Interpreter.
* Click on "Add Interpreter"
* Select "On Docker"
* In the new Window select Create New for Docker Server
* In the new window add a friendly name for the docker server
* Ensure "Docker for Windows" is selected
* Click OK
* Ensure that the new Docker server is now selected
* In dockerfile locate and select the dockerfile in dev
* Click next
* Await for the output to finish then click next again
* Select the location of the Python interpreter (/usr/local/bin/python3)
* Click create
* Click apply and close settings pane

PyCharm now has a Python interpreter based in a Docker container, we now have to configure PyCharm to use it.

* In the top right click "Edit COnfigurations"
* Click the + symbol on the top left and select "Django Server"
* Enter a name that represents the project (such as devfaq)
* Enter 0.0.0.0 for host and 80 for port
* Select run in browser and enter "http://dev-faq.com:8080/"
* Enter "PYTHONUNBUFFERED=1;DJANGO_SETTINGS_MODULE=devfaq.settings" for environment variables
* In python interpreter select the interpreter you created earlier, it should contain the name you gave it
* Check "Add source roots to PYTHONPATH"
* Click apply

You should now have a fully functional dev environment that you can run and debug as normal.

## Accessing the terminal

I am currently looking at the best way to access the terminal. At present however you can do the following:

From the terminal tab in pycharm run:

* `docker container ls`
* This will output the current running containers. Locate the one using image dev_web
* Copy the associated "CONTAINER ID"
* Run the command `docker exec -it CONTAINER_ID /bin/sh`

As long as the container is still running you should now be presented with the command prompt from within the container.

If you do not have a container running and wish to enter a container without PyCharm running or debugging the code you can simply enter the command `dockedr run -it dev_web /bin/sh`.

## To Note

You may notice that we specified host as port 80 but in the browser section we entered 8080. 80 is a protected port on any operating system. To minimise differences between the docker container and how production is planned to be setup the code is set to run on port 80. The docker container aliases the port to port 8080 so that the operating system does not try to block this.

When running the code you may also notice that the output states "Starting development server at http://0.0.0.0:80/". As far as the docker container is concerned this is correct, however, to access the site you should use http://dev-faq.com:8080 (or any subdomain).