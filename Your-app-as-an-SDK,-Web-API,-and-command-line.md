## Slides

* [https://docs.google.com/presentation/d/14jAuJ5yEChNyX-glEAgmxtJd5Ys_VGSDG8fAWcpYp7Q/edit?usp=sharing](https://docs.google.com/presentation/d/14jAuJ5yEChNyX-glEAgmxtJd5Ys_VGSDG8fAWcpYp7Q/edit?usp=sharing)

## Repositories

Here are the repositories by layer:

1. [https://github.com/barobba/your-app-library](https://github.com/barobba/your-app-library)
2. [https://github.com/barobba/your-app-webapi](https://github.com/barobba/your-app-webapi) ← Runs your server
3. [https://github.com/barobba/your-app-webapi-client](https://github.com/barobba/your-app-webapi-client)
4. [https://github.com/barobba/your-app-command-line](https://github.com/barobba/your-app-command-line)  ← Your command line application

**Requirements:**

* Python 3.7+

**Notes:**

The higher-numbered layers incorporate the lower-numbered layers, for this demo.

* Your **command line** uses your **"client"** for the Web API.
* Your **Web API** uses your **application library**.


## Instructions for Web API

To run the Web API:

```bash
pip install -r requirements.txt  # Installs public libraries

python main.py
```

Notes:

* We already installed your **application library** at the base path, using the bash script `./requirements-install.sh`. This might be needed if your repo is "private".
* The `requirements.txt` file specifies the version numbers. This is important to make sure everything is compatible.

## Instructions for command line application

To run the commands:

```bash
pip install -r requirements.txt

python -m your_app.cli
```

To build the application:

```bash
pip install wheel

python setup.py sdist bdist_wheel
```

To install the application:

```bash
pip install ./dist/your_app-0.1.0.tar.gz
```

To run the application:

```bash
yourapp                    # Displays usage

yourapp do-something       # Calls your script in /scripts directory

yourapp directory -h       # Displays "directory" command usage

yourapp directory list     # Uses your Web API client to call your server

yourapp service -h         # Displays "service" command usage
```

Notes:

* Some of the example commands call your Web API and expect it to be running at `http://127.0.0.1:5000`. You can update the code to run a different script that doesn't use your Web API, or point to a different URL, or to be more configurable so the user can specify the URL (via command line option or in a config file).