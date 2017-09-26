All commands here are in a bash terminal (from MSYS-Git, but cygwin should work the same).

This creates a [Virtual Environment](https://docs.python.org/3/tutorial/venv.html) to install all dependencies into, keeping your environment self-contained and clean.

* Install [Python 3.6](https://www.python.org/downloads/windows/)
* Clone the client repo
* `cd` into the client repo
* Create virtualenv: `python -m venv <venvpath>`
  * You may need to use the full path to python if you did not install it into your system path
  * `<venvpath>` here and in the following steps should always be the full path to a location where you have access (For example, `c:/users/<username>/fafclient-venv`)
* Activate venv
   * how to do that depends on whether you are using cmd or bash
   * bash: `source <venvpath>/Scripts/activate`
   * cmd: `<venvpath>/Script/activate.bat`
* `pip install pyqt5`
* `pip install https://github.com/FAForever/python-wheels/releases/download/2.0.0/pywin32-221-cp36-cp36m-win32.whl`
* `pip install pytest`
* `pip install -r requirements.txt`
* Add pywin32 libs to path
  * bash: `export PATH=<venvpath>/Lib/site-packages/pywin32_system32:$PATH`
  * cmd: ??

That's all! `python src` and `python runtests.py` should now work, provided your working directory is a checkout of the client repository.

You will have to activate the venv and make sure the pywin32 libs are in path every time you launch a new terminal.