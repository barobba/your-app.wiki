**Slides:**
* [https://docs.google.com/presentation/d/14jAuJ5yEChNyX-glEAgmxtJd5Ys_VGSDG8fAWcpYp7Q/edit?usp=sharing](https://docs.google.com/presentation/d/14jAuJ5yEChNyX-glEAgmxtJd5Ys_VGSDG8fAWcpYp7Q/edit?usp=sharing)

**Repositories:**

* [https://github.com/barobba/your-app-library](https://github.com/barobba/your-app-library)
* [https://github.com/barobba/your-app-webapi](https://github.com/barobba/your-app-webapi)
* [https://github.com/barobba/your-app-webapi-client](https://github.com/barobba/your-app-webapi-client)
* [https://github.com/barobba/your-app-command-line](https://github.com/barobba/your-app-command-line)

**Requirements:**

* Python 3.7+

**Instructions for Web API:**

To run the Web API:

    ./requirements-install.sh  # Manually installs "your library" at base path

    pip install -r requirements.txt  # Installs public libraries

    python main.py

Notes:

* The first line manually pulls a repo into the base path. This might be needed if your repo is "private".
* Notice the `requirements.txt` file specifies the version numbers. This is important to make sure everything is compatible.

**Instructions for command line application:**

To run the command line:

    pip install -r requirements.txt

    python -m your_app.cli

Building the command

    pip install wheel

    ./build.sh  # Or run: python setup.py sdist bdist_wheel

Installing the command

    pip install ./dist/your_app-0.1.0.tar.gz

Running command

    your_app
