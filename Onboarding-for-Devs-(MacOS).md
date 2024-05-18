### Preliminaries
1. Download [VSCode](https://code.visualstudio.com/Download)
1. MacOS folks will want [homebrew](https://brew.sh)
    - **IF you have an M1 Mac** and your computer 'inherited' homebrew from a non-M1 device you will likely need to reinstall homebrew:
      - To uninstall: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/uninstall.sh)"`
      - To reinstall: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
    - After the installation, your terminal will prompt you to run three commands; run them. If there's no output following those 3 you're probably good 👍
    - To verify installation worked, run `brew -v` which will print the installed version of homebrew.
    - Ensure XCode is installed from the app store (M2 Macs probably don't need)
    - Grab the XCode command line tools by running `xcode-select --install` (M2'ers included)
1. Python 3.8 (not a newer version)
    - as we are using an older version of python, it's useful to have a version manager such as asdf or pyenv
        1. install [asdf](https://asdf-vm.com/guide/getting-started.html)
        2. Install python dependencies with `brew install openssl readline sqlite3 xz zlib tcl-tk`
        3. Add the asdf Python plugin with `asdf plugin add python`
        4. now you're able to install specific python versions. We want Python 3.8 though, so to see the list of available 3.8 releases, run `asdf list all python 3.8`
            - any of the versions output by the last command should suffice, the rest of the guide will be using `3.8.16`
        5. To install, run `asdf install python 3.8.16`, or whichever `3.8.X` you opted for
2. Node 16.8+ (but < 17), preferably installed via nvm
    - Run `brew install nvm`
    - **Add nvm to your ~/.zshrc using the instructions that brew gives you after the install.**

```
export NVM_DIR="$HOME/.nvm"
[ -s "$(brew --prefix)/opt/nvm/nvm.sh" ] && \. "$(brew --prefix)/opt/nvm/nvm.sh" # This loads nvm
[ -s "$(brew --prefix)/opt/nvm/etc/bash_completion.d/nvm" ] && \. "$(brew --prefix)/opt/nvm/etc/bash_completion.d/nvm" # This loads nvm bash_completion
```

  - Finally, `nvm install 16.8.x`, where x >= 8

1. The backend is scaffolded by [Postgres](https://www.postgresql.org/download/)
   - install by running:
     - `brew install postgresql@14` 
     - then `brew install --cask pgadmin4` if you want a GUI (pgadmin4) for the postgres work

1. If you don't have [git](https://git-scm.com) already, go *git* it 🤪
   - `brew install git`
   - [Github Desktop](https://desktop.github.com)
     - **Note for apple silicon:** make sure you select the Apple Silicon link that is somewhat hidden below the big purple download button

1. Fork *both* project repositories:
   1. [Backend](https://github.com/JMU-CIME/CPR-Music-Backend)
   2. [Frontend](https://github.com/JMU-CIME/CPR-Music)

1. Clone your forks (not the upstream, i.e., **not** the JMU-CIME repos)
   1. You can find the appropriate URL by clicking on the green 'Code' button at the top right of your Github screen. Ensure that the 'Local' tab at the top is selected, and unless you have made github aware of any SSH keys, choose `HTTPS` and copy that link.
   2. If you have a preferred method of cloning onto your local machine, do it. Otherwise two relatively painless methods are to:
      1. Use [SourceTree](https://www.sourcetreeapp.com):
          - Select 'New' after launching SourceTree
          - Then 'Clone from URL`
          - Paste the URL you just copied
          - Select a destination (directory) for the local clone
      2. Use VSCode's source control features:
          - By following [this guide](https://code.visualstudio.com/docs/sourcecontrol/intro-to-git)
            - **Note** you need not go past "Clone a repository locally" in the linked guide above.
   1. Once cloned, run the following from a terminal within your clone's directory as a smoke test `git remote -v`
      - Ensure that the outputted lines beginning with `origin` are followed by **your** fork's URL and not `...JMU-CIME/...`

### Backend Setup
1. Setting your python version for the project
   - We didn't forget about our good friend `asdf`
   - from your terminal, `cd` to the **parent directory** of your backend clone
   - run `asdf local python 3.8.16`, or whichever `3.8.X` you opted for
     - verify that did the trick by running `python --version`. The output should match your selected python `3.8.X`

1. Database configuration with pgadmin4
   - Launch pgadmin4
     - Note that if you installed pgadmin4 with homesbrew as the guide suggested above, your username and password are your MacOS username and password, otherwise the username is most likely `postgres` and you would have been prompted for a master password during install.
   - On the pgadmin dashboard/landing page, click "Create a Server"
     - Under the `General` tab, give the server a meaningful nam, MusicCPR is probably a pretty good one
     - Under the `Connection` tab, enter `localhost` in for `Host name/address`, and ensure that the `Port` is set to 5432
     - Still within the `Connection` tab, enter your username/password (see note above underneath "Launch pgadmin4")
   - Create a new database using pgadmin4:
     - Right click your newly created server, then select `Create > Database`
       - Enter a name, I'm just using `teleband`
       - ensure the `Owner` is yourself/the user you have been using thus far
       - `Save` 💾
  
1. Making your local clone 'aware' of the database
   - Create a new file called `.env` in the `CPR-Music-Backend` directory
   - Add one of the two following lines:
      1. **if you did not specify a master password when setting up pgadmin4** (ie, you installed using homebrew)
         - `DATABASE_URL=postgres:///teleband`
      2. **if you specified a master password when setting up pgadmin4** (ie, you did not install using homebrew)
         - `DATABASE_URL=postgres://user:pass@localhost/teleband`
         - where `user` and `pass` are the username and password you have been using thus far.

1. Fetch the `accompaniments` and `sample_audio` folders from a teammate
   - Create a new folder within the `teleband` folder in your backend clone called `media`
   - paste the two folders in there
     - **Ensure that the newly created folders are "greyed out" in the VSCode file explorer side pane**  

1. Setting up the venv (Virtual Environment)
   - in your terminal, `bash`, `zsh`, VSCode integrated terminal, etc., 
     - `cd` to the **parent directory** of your backend clone
     - create your venv by running `python3 -m venv venv-musiccpr`
     - `cd` back into your backend clone

1. Activate the venv **note: you will need to do this frequently, i.e., each time you start working on the project**
   - run source `../venv-musiccpr/bin/activate`
     - If the command is successful, your shell prompt should now be prefixed with `venv-musiccpr` (assuming you chose the name `venv-musiccpr` for your venv)

1. Server Setup
    1. Upgrade `pip` with `pip install --upgrade pip`
    1. Install backend dependencies with `pip install -r requirements/local.txt` (this can take a minute 🥱)
    1. If you're still awake (just kidding it doesn't take *that* long), run `python manage.py migrate`
    1. Now, create a `superuser` for the django-administration pages, `python manage.py createsuperuser`
        - **do not forget the username/password you choose here**
        - the email you choose does not need to be real (but it does have to validate)

1. Run the server 🏃
    - Run `python manage.py runserver`
    - Cross your fingers
      - If all is swell you should see some output like the following:

```
System check identified no issues (0 silenced).
May 17, 2024 - 22:26:26
Django version 3.2.11, using settings 'config.settings.local'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```

**Now, in order to login, you must go to http://127.0.0.1:8000/admin/, not just http://127.0.0.1:8000/ which you'll note is what was output after running the server**

### Frontend Setup
1. `cd` into your frontend clone, or use the integrate terminal after opening the frontend clone in VSCode
2. Run `npm i`
   - This will install all dependencies listed in `package.json` (and the dependencies' dependencies and so on... 🔄)
3. Create a file in the root of the frontend called, `.env.local` and make the contents:
```
SECRET=idkjustpleasehavesomethingfortesting
NEXTAUTH_URL="http://localhost:3000"
```
4. Launch the whole thing
   1. Ensure the backend is still running, if not, run `python manage.py runserver` from within your backend clone
   2. run `npm run dev`
   3. In a browser (aka firefox 🦊), navigate to http://localhost:3000
   4. Everything, *should* be wunderbar 
      - Celebrate 🥳

### Quotidian Setup
(Daily setup)
1. Check that your forks are up to date
   1. Go to your fork's webpage on github, if you see a line that says "this branch is X commits behind `JMU-CIME/...`", then click the fun "Sync fork" button to the right 🚰
1. Activate your environment
   1. `cd` into your backend clone
   2. run `source ../venv-musiccpr/bin/activate`
1. Run the backend:
   1. still within your backend clone,
   2. run `python manage.py runserver`
   3. **Do not quit/kill the backend while working ☠️**
1. Run the frontend:
   1. `cd` to your frontend clone
   2. run `npm run dev`
   3. Navigate to http://localhost:3000
1. Enjoy coding 🤗 