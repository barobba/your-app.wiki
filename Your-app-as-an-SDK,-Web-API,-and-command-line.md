**Slides:**
* [https://docs.google.com/presentation/d/14jAuJ5yEChNyX-glEAgmxtJd5Ys_VGSDG8fAWcpYp7Q/edit?usp=sharing](https://docs.google.com/presentation/d/14jAuJ5yEChNyX-glEAgmxtJd5Ys_VGSDG8fAWcpYp7Q/edit?usp=sharing)

**Repositories:**

The Web API and command line:

* [https://github.com/barobba/your-app-webapi](https://github.com/barobba/your-app-webapi), **layer 2**
* [https://github.com/barobba/your-app-command-line](https://github.com/barobba/your-app-command-line), **ayer 4**

Your library and client:

* These are mainly for getting the concept across, and are used by the Web API and command line applications above.
* [https://github.com/barobba/your-app-library](https://github.com/barobba/your-app-library), **layer 1**
* [https://github.com/barobba/your-app-webapi-client](https://github.com/barobba/your-app-webapi-client), **layer 3**

**Requirements:**

* Python 3.7+

## Instructions for Web API

To run the Web API:

    pip install -r requirements.txt  # Installs public libraries

    python main.py

Notes:

* Notice the `requirements.txt` file specifies the version numbers. This is important to make sure everything is compatible.
* We already installed "your library" at the base path, using `./requirements-install.sh`. This might be needed if your repo is "private".

## Instructions for command line application

To run the commands:

    pip install -r requirements.txt

    python -m your_app.cli

To build the application:

    pip install wheel

    python setup.py sdist bdist_wheel

To install the application:

    pip install ./dist/your_app-0.1.0.tar.gz

To run the application:

    yourapp
    yourapp do-something
    yourapp directory -h
    yourapp directory list
    yourapp service -h

Notes:

* The sample code requires Web API at `http://127.0.0.1:5000`. You can update the code to point to a different location, or to be more configurable.