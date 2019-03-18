## Table of Contents
* [User venv](#new-user-venv-on-r2d2)
* [Use existing Python to build virtual environment](#use-existing-Python-to-build-virtual-environment)

## New user **venv** on r2d2
The virtual user **venv** is created for managing all virtual environments and its password is `passwd4venv`. The home directory for it is `/home/envs`. There are Python virtual environments installed inside it.

### Install a package for Python virtual environment
When managing virtual environments, switch to user `venv` by `su venv`. The following shows the procedures to install a package:
```
tao@r2d2:~$ su venv
Password: 
venv@r2d2:/home/tao$ cd
venv@r2d2:~$ pwd
/home/envs
# pwd command shows where you are
venv@r2d2:~$ source /home/envs/VENV/PYENV/
bin/                include/            pip-selfcheck.json  share/
CHANGES             lib/                PKG-INFO.rst        
etc/                LICENSE             README.rst          
venv@r2d2:~$ source /home/envs/VENV/PYENV/bin/activate
(PYENV) venv@r2d2:~$ pip install jedi
Requirement already satisfied: jedi in ./VENV/PYENV/lib/python3.6/site-packages (0.13.2)
Requirement already satisfied: parso>=0.3.0 in ./VENV/PYENV/lib/python3.6/site-packages (from jedi) (0.3.3)
(PYENV) venv@r2d2:~$ deactivate 
venv@r2d2:~$ exit
exit
tao@r2d2:~$ 
```
After installing what you want, remember to deactivate the virtual environment and switch back to yourself.

## Use existing Python to build virtual environment
There is a compiled Python 3.6 in `/home/aardvark/tools/.local/python3/bin/python3.6` and also a system Python 3.2 in `/usr/bin/python` on r2d2. With an existing Python, one could easily build a Python virtual environment. ([Additional info](https://packaging.python.org/guides/installing-using-pip-and-virtualenv/))
### Link this Python to target folder (Optional)
Create a link file of Python3 to `/home/envs/local/bin`
```
venv@r2d2:~/local/bin$ ln -s /home/aardvark/tools/.local/python3/bin/python3.6 /home/envs/local/bin/python3.6
venv@r2d2:~/local/bin$ ln -s /home/envs/local/bin/python3.6 /home/envs/local/bin/python3
```
### Create a virtual environment with this Python
Here I use the user `venv` as an example. If you want to create Python virtual environment for your own, you don't need to switch to `venv`.

Create a folder for virtual environment with command `/path/to/python /path/to/virtualenv.py /path/to/folder` (for `virtualenv.py` you can directly use `/home/envs/packages/virtualenv-15.1.0/virtualenv.py`). Remember to use the correct Python. So it is better to provide the full path to that Python.
```
venv@r2d2:~$ /home/envs/local/bin/python3 /home/envs/packages/virtualenv-15.1.0/virtualenv.py /home/envs/VENV/PYENV
Using base prefix '/home/aardvark/tools/.local/python3'
New python executable in /home/envs/VENV/PYENV/bin/python3
Also creating executable in /home/envs/VENV/PYENV/bin/python
Installing setuptools, pip, wheel...done.
```
Then in the folder which you set the path and name, pip has been generated inside (`/home/envs/VENV/PYENV/bin/pip`).

Activate this virtual environment and the default Python in this environment is the one you set when creating this environment.
```
venv@r2d2:~$ source /home/envs/VENV/PYENV/bin/activate
(PYENV) venv@r2d2:~$ which python
/home/envs/VENV/PYENV/bin/python
```
Now under this environment, you can install packages like `pip install numpy` and also do anything with Python.

### Python2
Error when building Python2 virtual environment.
```
venv@r2d2:~$ /home/envs/local/bin/python2.7 /home/envs/packages/virtualenv-15.1.0/virtualenv.py /home/envs/VENV/PY2ENV
New python executable in /home/envs/VENV/PY2ENV/bin/python2.7
Also creating executable in /home/envs/VENV/PY2ENV/bin/python
Traceback (most recent call last):
  File "/home/envs/packages/virtualenv-15.1.0/virtualenv.py", line 2328, in <module>
    main()
  File "/home/envs/packages/virtualenv-15.1.0/virtualenv.py", line 713, in main
    symlink=options.symlink)
  File "/home/envs/packages/virtualenv-15.1.0/virtualenv.py", line 925, in create_environment
    site_packages=site_packages, clear=clear, symlink=symlink))
  File "/home/envs/packages/virtualenv-15.1.0/virtualenv.py", line 1370, in install_python
    os.symlink(py_executable_base, full_pth)
AttributeError: 'module' object has no attribute 'symlink'
```
Changing the version of virtualenv didn't solve this error.  
While using the system Python2 does not raise this error.
```
venv@r2d2:~$ python /home/envs/packages/virtualenv-16.3.0/virtualenv.py /home/envs/VENV/PY2ENV
New python executable in /home/envs/VENV/PY2ENV/bin/python
Installing setuptools, pip, wheel...
done.
```

## Run Jupyter
Before starting jupyter notebook, set a password first then you don't need to copy the token every time you login. Password for jupyter is `passwd4jupyter`.
```
(PYENV) tao@r2d2:~$ jupyter notebook --generate-config
Overwrite /home/tao/.jupyter/jupyter_notebook_config.py with default config? [y/N]y
Writing default config to: /home/tao/.jupyter/jupyter_notebook_config.py
(PYENV) tao@r2d2:~$ jupyter notebook password
Enter password:
Verify password:
[NotebookPasswordApp] Wrote hashed password to /home/tao/.jupyter/jupyter_notebook_config.json
```

## Build Python 3.7
```
$ sudo ./configure --prefix=/usr/local/pythons
$ sudo make
Python build finished successfully!
The necessary bits to build these optional modules were not found:
_dbm                  _gdbm                 _ssl               
_uuid                                                          
To find the necessary bits, look in setup.py in detect_modules() for the module's name.


The following modules found by detect_modules() in setup.py, have been
built by the Makefile instead, as configured by the Setup files:
_abc                  atexit                pwd                
time                                                           


Failed to build these modules:
_ctypes               _lzma                    
```

For `lzma`， download source package `xz-5.2.4` (there might be problems if use other versions of xz) which in `/home/tao/packages/xz-5.2.4.tar.gz`, and unzip it by `tar xzf xz-5.2.4.tar.gz`.
```
tao@r2d2:/home/envs/packages/xz-5.2.4$ ./configure --prefix=/home/envs/local

XZ Utils 5.2.4
...
tao@r2d2:/home/envs/packages/xz-5.2.4$ make -j4 & make install
```

Rebuild Python
```
tao@r2d2:/home/envs/packages/Python-3.7.2$ ./configure --prefix=/home/envs/pythons LDFLAGS="-L/home/envs/local/lib"
```