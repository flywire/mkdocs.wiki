# Development

These instructions explain how to run the wiki locally and reload it back to a GitHub repository.

1. Download and install:
    * `git` (or `git for windows`)
    * `Python V3`

1. Install a local version of the wiki repository with git:

    * Create a repository folder and change into it. eg:

        `E:\source\repo`

    * Clone the repository with git:

        `git clone https://github.com/opensolarproject/OSPController.wiki.git`

1. Markdown variants are similar but there are differences so install a tweaked fork of MkDocs in a python virtual environment:

    * Change into the project folder, eg: `E:\source\repo\OSPController.wiki`

    **This section not working - use https://github.com/flywire/mkdocs/wiki/Development/_edit#environment-setup**

    Setup virtual environment easily with `requirements.txt`:

    ```
    rm -r .venv/                           # Nuke the old environment if it exists
    ```

    ```
    python -m venv .venv                   # Make a blank new one
    cd .venv\Scripts
    activate
    pip install -r ..\..\.requirements.txt # Re-installs dependencies
    ```

    When you are finished run `deactivate`

1. In the project directory" `mkdocs serve`, open your browser and go to `http://127.0.0.1:8000/`

    As changed files are saved they will be updated in your browser.

-----

## Environment setup

The environment was setup by creating a python virtual environment installing the required packages:

Create virtual environment:

```
python -m venv .venv
cd .venv\Scripts
activate
```

Install packages:

```
pip install git+https://github.com//flywire/mkdocs@GitHub-wiki
pip install git+https://github.com/cmitu/mkdocs-altlink-plugin/
```

Save the environment:

`pip freeze > .requirements.txt`

-----

## Tweak MkDocs
If you'd like to change the source code then:

1. Fork the branch in GitHub.

1. Setup `git` `python` and the project folder as described above.

1. `git clone -b <branch> <remote_repo>`

    eg: `git clone -b GitHub-wiki https://github.com/flywire/mkdocs`

1. git commit changes

1. Push changes back to the repository with git:

    `git push https://github.com/opensolarproject/OSPController.wiki.git`
