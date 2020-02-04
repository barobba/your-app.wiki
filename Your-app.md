**Slides:**
* [https://docs.google.com/presentation/d/14jAuJ5yEChNyX-glEAgmxtJd5Ys_VGSDG8fAWcpYp7Q/edit?usp=sharing](https://docs.google.com/presentation/d/14jAuJ5yEChNyX-glEAgmxtJd5Ys_VGSDG8fAWcpYp7Q/edit?usp=sharing)

**Repositories:**

* [https://github.com/barobba/your-app-library](https://github.com/barobba/your-app-library)
* [https://github.com/barobba/your-app-webapi](https://github.com/barobba/your-app-webapi)
* [https://github.com/barobba/your-app-webapi-client](https://github.com/barobba/your-app-webapi-client)
* [https://github.com/barobba/your-app-command-line](https://github.com/barobba/your-app-command-line)

**Requirements:**

* Python 3.7+

**Instructions:**

To run the Web API:

We are manually pulling in a repo to the base path. This might be needed if your repo is "private".

    ./requirements-install.sh  # Run script to manually install a dependency at base path

    python main.py

To run the command line:

    pip install -r requirements.txt

    python -m your_app.cli
