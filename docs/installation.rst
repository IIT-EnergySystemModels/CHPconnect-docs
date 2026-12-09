===========================
Installation and user guide
===========================

**CHPconnect** is written in Python. Python is an interpreted, high-level, general-purpose programming language. Please follow the next steps for its installation with Administrator privileges:

1. Install `Miniconda <https://repo.anaconda.com/miniconda/>`_.

   Conda is an open-source package management system and environment management system that runs on Windows, MacOS, and Linux. Miniconda is a free minimal installer for conda.

   .. note::

      * During the installation procedure, keep both checkboxes "modify the PATH" and "register Python" selected!

      * If Miniconda or Aanconda was installed previously, please check that **Python** is registered in the environment variables.

2. In the desktop menu, open Anaconda Powershell Prompt (Miniconda3) with Administrator privileges, and install additional packages for **optimization** from conda:

   +---------+----------------------------------------------------------------------------------------------------------------------------+
   | Package | Instruction                                                                                                                |
   +=========+============================================================================================================================+
   | pandas  | ``conda install pandas``                                                                                                   |
   +---------+----------------------------------------------------------------------------------------------------------------------------+
   | psutil  | ``conda install psutil``                                                                                                   |
   +---------+----------------------------------------------------------------------------------------------------------------------------+
   | pyomo   | ``conda install -c conda-forge pyomo``                                                                                     |
   +---------+----------------------------------------------------------------------------------------------------------------------------+

3. Install one of the available **optimization solvers**:

   +---------+----------------------------------------------------------------------------------------------------------------------------+
   | Solver  | Instruction                                                                                                                |
   +=========+============================================================================================================================+
   | glpk    | ``conda install glpk``                                                                                                     |
   +---------+----------------------------------------------------------------------------------------------------------------------------+
   | gurobi  | ``conda install -c gurobi gurobi`` (only if a Gurobi license is available)                                                 |
   +---------+----------------------------------------------------------------------------------------------------------------------------+
   | cbc     | ``conda install -c conda-forge coincbc``                                                                                   |
   +---------+----------------------------------------------------------------------------------------------------------------------------+
   | scip    | download executable from `SCIP <https://www.scipopt.org/index.php#download>`_ and when installing allow add the path       |
   +---------+----------------------------------------------------------------------------------------------------------------------------+

4. Install additional packages for **map plotting** from conda:

   +------------+------------------------------+
   | Package    | Instruction                  |
   +============+==============================+
   | matplotlib | ``conda install matplotlib`` |
   +------------+------------------------------+
   | cartopy    | ``conda install cartopy``    |
   +------------+------------------------------+
   | altair     | ``conda install altair``     |
   +------------+------------------------------+
   | plotly     | ``conda install plotly``     |
   +------------+------------------------------+
   | colour     | ``conda install colour``     |
   +------------+------------------------------+

5. Update all the packages and check consistency among them:

   .. code-block::

      conda update conda
      conda update --all


Code editors
------------

Python language can be coded in PyCharm, Google Colaboratory, Notepad++, Jupyter Notebooks, or Visual Studio.

* Use of **Pycharm**

  * Install `Pycharm Community for Windows <https://www.jetbrains.com/pycharm/download/#section=windows>`_
  * Click on Configuration -> Settings...
  * On the left bar, click on Project Interpreter
  * Up on the right menu, click on the cogwheel and select Add...
  * Choose a New environment:

    * Location: select the folder envs inside the folder where Miniconda3 has been installed (e.g., C:\ProgramData\Miniconda3)
    * Base interpreter: select the path corresponding to the python.exe file inside the folder Miniconda3

* Use of **Google Colaboratory**

  * Go to `Google Colaboratory <https://colab.research.google.com/>`_ and sign in suing your Gmail account
  * The installation of pyomo and glpk must be done every time you enter in Google Colaboratory. Install pyomo and glpk using:

    .. code-block::

       pip install pyomo
       apt install glpk-utils libglpk-dev
       pip install glpk

  * If you want to save the code, input data, and output results, you must move them to your space in GoogleDrive.


Using GitHub
------------

Quickstart
~~~~~~~~~~

1. To execute the model, first you will need to **sign in** in GitHub.

   * If you don't have an account, create one and sign in using `this link <https://github.com/join>`_.
   * Downloading `GitHub Desktop <https://desktop.github.com>`_ is a good idea if you want to work with a Graphical User Interface, instead of text commands.
     You can find an installation guide `here <https://docs.github.com/en/desktop/installing-and-configuring-github-desktop/overview/getting-started-with-github-desktop>`_.

2. To **access** the repository, click on the invitation link sent to you by the repository owner.

3. You can now **clone** the repository. When you do so, its files are downloaded to your computer and a connection is created, so that you can work locally and then push changes back to your remote branch. Cloning with HTTPS is recommended:

   * Go to GitHub's repository main page, click on the green button **"Code"** at the right side and copy the URL with HTTPS.
   * Open a terminal, select the local directory where you want the project to be cloned, and run the following command:

     .. code-block::

        $ cd <your-directory-path>
        $ git clone <HTTPS URL>

   .. note::

      * To check if Git is already installed on your computer, open a terminal and run ``git --version``. If the command isn't recognized, you have to `install Git <https://docs.gitlab.com/ee/topics/git/how_to_install_git/index.html>`_.

4. You can create your own **branch**. You can work on your branch without affecting other branches:

   * From browser: on GitHub's repository main page, click on the **"main"** button at the left side, fill in the space with the desired name and confirm it by clicking on **"create branch: 'your-branch' from 'main'"**.
   * From terminal:

     .. code-block::

        $ cd <your-path>
        $ git checkout -b <your-branch>
        $ git push origin <your-branch>

   .. note::

      * To switch back to the main branch, run ``git checkout main``
      * To change to your branch, run ``git checkout <your-branch>``
      * To check in which branch you are working on locally, run ``git branch``


Useful commands
~~~~~~~~~~~~~~~

* Check files that have changes: ``git status``
* Add, commit and push local changes:

  .. code-block::

     $ git add <file-name>
     $ git commit -m "description of commit"
     $ git push origin <your-branch>

* Update your local repository with the newest commits: ``git pull``
* View differences between branches: ``git diff <main> <your-branch>``
* Delete changes in a branch: ``git checkout .``


Updating a branch
~~~~~~~~~~~~~~~~~

In case that **new commits have been added to the main branch and you want to update your personal branch**, you should follow these steps:

1. Go to your local project, activate the virtual environment, and check branch status:

   .. code-block::

      $ cd <your-path>
      $ conda activate <your-env>
      $ git branch
      $ git status

2. **If required**, add files to your branch:

   In case ``git status`` returns the following statement:

   .. code-block:: text

      Changes not staged for commit:
          (use "git add <file>..." to update what will be committed) (...)
              modified: <file>

   You need to add, commit and push all the files listed after "modified" **in their respective path**:

   .. code-block:: bash

      $ cd <folder-path>
      $ git add <file-name>
      $ git commit -m "added <file-name>"
      $ git push origin <your-branch>

3. Update the local master branch:

   .. code-block::

      $ git checkout <main>
      $ git pull

4. Check out back to your branch and merge the changes from master into your local branch:

   .. code-block::

      $ git checkout <your-branch>
      $ git merge <main>

5. Push the changes in order to update it on GitHub:

   .. code-block::

      $ git push origin <your-branch>

And that's it!

.. note::

   If, for whatever reason the procedure did not work, visit `GitHub Gist <https://gist.github.com/whoisryosuke/36b3b41e738394170b9a7c230665e6b9>`_, or else try the following:

   .. code-block::

      $ git pull origin <your-branch>
      $ git push origin <your-branch>