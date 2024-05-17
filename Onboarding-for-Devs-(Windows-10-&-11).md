### Preliminaries
1. Download [VSCode](https://code.visualstudio.com/Download)
1. This project uses Python 3.8
   - If you do not anticipate needing a different/up-to-date version of python for other projects, you can just install a [python 3.8.X](https://www.python.org/downloads/windows/)
   - Otherwise you should use [`pyenv-win`](https://pypi.org/project/pyenv-win/) or something like it. this guide uses `pyenv`:
     - **Note:** The following steps are predicated on not having a globally installed version of Python already. Pyenv will allow you to set a global python version, so it shouldn't hurt to uninstall your preexisting version so long as you remember to use Pyenv to install, then set that version globally with pyenv global X.X.X
       - e.g., if you previously had python 3.11.8 on your machine, you can switch over to using pyenv by uninstalling Python3.11 and Python Launcher in "Apps > Installed Apps" in Windows settings, and then run: `pyenv install 3.11.8 ; pyenv global 3.11.8` after following the pyenv install steps below

     - To install, launch powershell **with administrative privileges** then run this (one) command: `Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/pyenv-win/pyenv-win/master/pyenv-win/install-pyenv-win.ps1" -OutFile "./install-pyenv-win.ps1"; &"./install-pyenv-win.ps1"`
     - You may run into this error: `File C:\WINDOWS\system32\install-pyenv-win.ps1 cannot be loaded because running scripts is disabled on this
system.`
        - In which case, run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine`
        - and then repeat the first command.
     - Verify install was successful by relaunching powershell and running `pyenv --version`
     - Now use `pyenv` to install a version of python 3.8. 
       - To see available options, run `pyenv install -l | findstr 3.8`.
       - **This guide uses version 3.8.10**, so to install 3.8.10, you would run `pyenv install 3.8.10`
1. Get C++ Build Tools
    - Click the `Download Build Tools` button on [this site](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
    - Run the installer, and then select "Desktop Development with C++" when the larger window with multiple options appears, and click "Install"
      - **Note:** the download can take rather long.
2. **Make forks of the MusicCPR repositories**
   - [Backend](https://github.com/JMU-CIME/CPR-Music-Backend)
   - [Frontend](https://github.com/JMU-CIME/CPR-Music)

3. Clone your forks to your machine.
     - if you have not already installed  [git](https://git-scm.com/downloads) on your machine, now is a good time do so. This [guide](https://code.visualstudio.com/docs/sourcecontrol/intro-to-git) from the VSCode folks should help you get everything running smoothly
       - **Note**: for the purposes of this setup you only need to read up to and including the section titled, "Clone a repository locally"
   - You can clone via command line or VSCode, and you probably will want to clone them into the same parent directory, one that is easy for you to find and does not contain other projects needing different versions of python.
   - As a smoke test, run `git remote -v` and ensure that the lines beginning with `origin` have your fork's URL listed and not `...JMU-CIME/...` (`upstream` should have the JMU-CIME urls listed).
   - `cd` into the parent directory of your two repositories and run `pyenv local 3.8.10`
4. Install `nvm`
   - follow the steps [here](https://github.com/coreybutler/nvm-windows#installation--upgrades)
   - install Node 16.8+ (but < 17). The rest of this guide uses version 16.8.0. Run: `nvm install 16.8.0`
   - `cd` into the parent directory of your repositories and run `nvm use 16.8.0`
   - Verify `npm --version` runs successfully. It will output whichever `npm` version is associated with nvm 16.8.0.
5. The backend is built with Postgres
    - download and run the installer for postgresql 14.12 [here](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)
    - select all 4 components during install
    - enter a password when prompted, **and do not forget it**
    - choose port 5432
  
### Backend Setup
1. Set up the database
   - Launch pgadmin4, and in the Dashboard under Quick Links, click `Add New Server`
   - Under the `General` tab, give the server a meaningful name, MusicCPR is probably a good one, and is how the rest of the guide will reference it.
   - Under the `Connection` tab, enter `localhost` in for `Host name/address`, and ensure that the `Port` is `5432`.
   - Still within the `Connection` tab, enter your password once more, toggle `Save password` if you'd like, and then hit `Save`
   - Right click the `MusicCPR` server and select `Create > Database`
     - Enter a name, I'm just using `teleband`
     - ensure the `Owner` is the user you've been using so far (most likely just `postgres`)
     - hit `Save`
1. Make your local clone aware of the database
   - create a file named `.env` inside your `CPR-Music-Backend` directory
   - add the following line:
     - `DATABASE_URL=postgres://user:pass@localhost/teleband`
     - where `user` and `pass` are the username and password you have been using thus far.
1. Set up and activate a virtual environment
    - `cd` into the parent directory of your repositories
    - run `python -m venv venv-musiccpr`
    - `cd` back into the backend directory
    - run `..\venv-musiccpr\Scripts\Activate.ps1`
      - Your shell prompt should be prefixed with `(venv-musiccpr)` now
1. Fetch the `accompaniments` and `sample_audio` folders from a teammate
    - make a new folder in the `teleband` directory called `media` and place the two folders there
      - **Note:** make sure the `media` folder and its contents are "greyed out" in the VSCode File Explorer sidebar.
1. Set up the server
    - `cd` into the backend
    - You likely need to upgrade pip, so run `python -m pip install --upgrade pip`
    - Now run `pip install -r .\requirements\local.txt`
    - migrate by running `python manage.py migrate`
    - make a superuser with `python manage.py createsuperuser`
      - **Note:** don't forget your username and password
      - you don't have to use a real email address
1. Run the server
    - run `python manage.py runserver`
    - go to a browser (aka firefox), and navigate to `http://127.0.0.1:8000/admin/`
      - **Note** the url that is presented in the terminal does not end with `admin/`. To login to the django administration interface the url **must** end with `admin/`. You can just append it in the browser after `ctrl`+clicking the terminal url though.
    - login with your **superuser** credentials
      - that's it for the backend! Superbe 🎶

### Frontend Setup
1. Install dependencies
   - `cd` into the frontend clone (Most likely your folder
   - run `npm i`
     - this will install all dependencies for MusicCPR listed in `package.json`
     - it can take a minute
   - don't worry about the `EBADENGINE` warnings 🤪
1. Run it
   - Make sure the backend is still running
   - then run `npm run dev`
   - navigate to http://localhost:3000
   - Everything *should* be wunderbar 👏

### Quotidian Startup
(Daily Startup)

1. Check that your fork is in sync 🚰
   - If it isn't, sync it up, either via commandline or your fork's page on github
1. Launch the backend
   - Still in powershell (apparently powershell can have issues but I have not encountered any at all)
   - activate the venv with `..\venv-musiccpr\Scripts\Activate.ps1`
     - If running into powershell issues, use a command prompt instead and activate venv with `..\venv\venv-musiccpr\Scripts\activate.bat`
   - check for migrations to be safe: `python manage.py migrate`
   - run the server: `python manage.py runserver`
   - Log in to the admin pages as your superuser at http://127.0.0.1:8000/admin/
   - **Note: do not kill/quit the server while working**
1. Start up the front end
   - `cd` to the frontend and run `npm run dev`
   - Navigate to http://localhost:3000

have fun coding 💪
  
