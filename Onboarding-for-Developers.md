## Install Required Program

Note: It is beneficial to follow the back-end installation steps even if you only plan on working on the front-end as the front-end won't work without the back-end.

Note: Skip to "Daily Start-Up Guide" for returning users who have already completed these steps

1. macOS users 
   1. Probably want to install [Homebrew](https://brew.sh/) (it's good for everything) (After the completion of the installation on the     terminal, it'll ask you to run 3 commands. If there's no output after running them, you're probably fine.)
      1. To verify that Homebrew is installed, you can run `$ brew -v` to see version information.
      1. IF YOU HAVE AN M1 MAC and your computer inherited Homebrew from a non-M1 device, you'll probably need to uninstall and reinstall it.
      1. Use `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/uninstall.sh)" ` in terminal to uninstall.
      1. Then reinstall with `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` 
   1. Make sure Xcode is installed from the app store.
   1. You might need to download the Xcode command line tools from developer.apple.com/ `xcode-select --install`.
1. [VS Code](https://code.visualstudio.com/)
1. python 3.8 (not 3.9 or 3.10) (MAC and LINUX users for now)
   - as we are using an older version of python, it's useful to have a version manager such as asdf or pyenv
   1. Install [asdf](https://asdf-vm.com/guide/getting-started.html). 
       * _only for macOS/linux_
   1. Install python dependencies with `brew install openssl readline sqlite3 xz zlib tcl-tk`.
   1. Then you can install the python plugin through asdf with `asdf plugin add python`.
   1. Once the plugin is installed, you need to install a python version 3.8. Use `asdf install python 3.8.16` (or other 3.8.? version of choice).
      - To see said versions, you can run `asdf list all python 3.8.` 

1. node 16.8+ (but < 17), preferably installed via nvm (Node Package Manager) or 
   - (on windows, which maybe happens automatically) chocolatey:
    ```
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
    exec $SHELL
    nvm install 16
    nvm use 16
    ```
   - on macOS
      1. `$ brew install nvm`
      1. Add nvm to your ~/.zshrc using the instructions that brew gives you after the install.
    ```
    export NVM_DIR="$HOME/.nvm"
    [ -s "$(brew --prefix)/opt/nvm/nvm.sh" ] && \. "$(brew --prefix)/opt/nvm/nvm.sh" # This loads nvm
    [ -s "$(brew --prefix)/opt/nvm/etc/bash_completion.d/nvm" ] && \. "$(brew --prefix)/opt/nvm/etc/bash_completion.d/nvm" # This loads nvm bash_completion
    ```
      1. `$ nvm install 16.x` where x >= 8
1. [Postgres](https://www.postgresql.org/)
   1. keep note of the username and password you create in the installation process (or when you launch it for the first time)
   1. macOS: `$ brew install postgresql@14` and `$ brew install --cask pgadmin4` if you want (pgadmin is a GUI for postgres)
1. [git](https://git-scm.com/downloads)
   1. macOS: `brew install git`
1. [GitHub Desktop](https://desktop.github.com/)
1. Fork project repositories
   1. https://github.com/JMU-CIME/CPR-Music-Backend
   1. https://github.com/JMU-CIME/CPR-Music
1. Clone the forks onto your local machine.
   1. You can find the appropriate URL by clicking on the green 'Code' button at the top right of your Github screen. Ensure that the 'Local' and 'SSH' tabs are selected, then copy the address you see there.
   1. Open SourceTree on your computer, and choose "New" then "Clone from URL". Paste the address you just copied. You'll also need to choose a destination path.
   - you might put it in `Documents/GitHub` or something like that (I usually consider putting them "side-by-side" in the filesystem).
   1. Press 'Clone'.

## Set Up the Backend 
### Setting Up Postgres
   1. Download pgAdmin4 from the Homebrew website
       - Once downloaded, open the app and create a master password of your choice (AND BE SURE TO NOT FORGET IT!)
       - Click on create a server and fill out the required red text
           - First tab: name the connection something like `local` or `MusicCPR`
           - connection tab
               - server: `localhost`
               - port: `5432`
               - user: if you installed with homebrew on a mac, the username and pw are your macos username and pw, otherwise the username is probably `postgres` and the password was likely something you were prompted for when installing postgres
   1. Create file called .env in project root (`/CPR-MUSIC-BACKEND/.env`) with this line: 
        - `DATABASE_URL=postgres://user:pass@localhost/teleband`
        - `user` and `pass` are the username and password of the postgres user you created
   1. Create Postgres Database in the pgAdmin program server with your created user
### Setting up the venv (Virtual Environment)
   1. Open a terminal (git bash, Terminal, command prompt, powershell)
        * For windows: press <kbd>windows</kbd> + <kbd>R</kbd> this should bring up the `Run Dialog` and type `cmd` and press <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>enter</kbd> to open the command prompt
   1. Navigate to the backend repo (the clone on your machine).
        1. Use `cd <place where you cloned it>`.
        1. Get the accompaniments files from a teammate and put them in `<place where you cloned backend>/teleband/media/accompaniments`.
        1. Use `dir` or `ls` to show the contents to make sure they were moved.
        1. Use `cd ..` to back up so you are in the directory containing the `CPR-Music-Backend` directory.
        1. Create a venv with `python3 -m venv venv-musiccpr`.
           - Optionally set a local version of python within your repo with `asdf local python 3.8.X`, where `X` is the python version you wish to use.
           - If this approach is taken, you can run any `python3` command/scripts with just `python` (i.e., instead of `python3 -m venv venv-musiccpr`, just '`python -m venv venv-musiccpr`.
           - On windows, you may be able to run as, `py -m venv venv-musiccpr`, if you enabled this option during python installation (needs verification that this works when installed via version manager).
        1. cd down into the cloned repo again: `cd CPR-Music-Backend`.
   1. Activate venv. (Note that you may have to do this frequently/each time you start working on the project)
        - Windows - `..\venv-musiccpr\Scripts\activate.bat`.
        - macOS - `source ../venv-musiccpr/bin/activate`.
            - If the server has been activated and everything worked, your command prompt should change.
            - if this doesn't work and you have pyenv, perhaps try creating a venv that way
### Set up the server
   #### With the activated venv in your `CPR-Music-Backend` directory, do the following:
   1. Install requirements `pip3 install -r requirements/local.txt` (this may take a while)
        1. You might need to run `pip3 install --upgrade pip` beforehand.
   1. `python3 manage.py migrate`
   1. `python3 manage.py createsuperuser`
        1. remember what you put here! Put it in a password manager or something.
        1. doesn't have to be a real email (but it has to validate the form).
   1. `python3 manage.py runserver`
   1. Fingers crossed everything worked!
   1. You need to login to http://127.0.0.1:8000/admin/ not http://127.0.0.1:8000/
        - Use the username and password you made with your superuser
## Set up the front end
   1. cd into the `/CPR-Music/`
   1. `npm i` (this will install the dependencies listed in `package.json` (and any of their dependencies, and so on)
   1. Create a file in the root of the frontend repository called `.env.local` (there should  already be `.env.production` and `.env.development`). In this file, have contents like: 
        ```
        SECRET=anythingyouwantexceptImNotSureWhatSymbolsAreOKInHere
        NEXTAUTH_URL="http://localhost:3000"
        ```
   1. `npm run dev`
   1. Go to http://localhost:3000
   1. Everything (*hopefully*) should be peachy!

# Daily Start-up Guide
1. Start-Up Back End in CMD Prompt (others might work but PowerShell has issues)
    * CD into the directory with CPR-Music-Backend
    * Run the command `..\venv\venv-musiccpr\Scripts\activate.bat` and make sure it has started up the virtual environment successfully
    * `python3 manage.py migrate`
    * Run the command `python manage.py runserver`
    * Don't quit the Back-End while working
2. Start-Up front end in a different terminal (I used the terminal in VS CODE)
    * CD into the directory with CPR-Music
    * Run the command `npm run dev`
    * Go to http://localhost:3000
    * Have fun working :)





# You can ignore the rest of this I think

## Fix for too new node version on windows

`choco install nodejs.install --version 16.13.0 --allow-downgrade` from [slack](https://lab-lab-lab.slack.com/archives/C03840V096Y/p1655259313927359?thread_ts=1655216949.529019&cid=C03840V096Y)

## Action Items
1. Form opinion about usefulness of WSL

## v0 login for testing (back over in https://tele.band)
1. student: `860f629b`
1. teacher:
    * `stewarmc@jmu.edu`
    * `J66aXbDYq7wHp6Ln2!VeF2CKrVGpwCV3N_NihpV_sApZ8kv2rok8cuLiZHrnAPmF`