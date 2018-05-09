### Jupyter notebook on remote server
The r2d2 server has been installed ipython and Jupyter. But the installation procedure is also presented here. So you don't need to install your ipython or Jupyter environment on r2d2.  
To use Jupyter notebook on remote server, first start Jupyter notebook service on that server. The ipython and Jupyter are installed currently only for the Python 2 virtual environment PY_VENV. So we have to first activate the python virtual environment and then start Jupyter notebook service without opening browser and specify a port number. Since the default port number of Jupyter notebook is 8888, we use some number other than 8888 here. Adding a & character after the shell command lets you continue to use the shell. You can also use _screen_ command or other ways to start jupyter notebook. After starting it, you can log out the server.  
```shell
[r2d2]$ source /home/aardvark/tools/VENV/PY_VENV/bin/activate
(PY_VENV) [r2d2]$ jupyter notebook --no-browser --port=8889 &
[1] 38636
```
Then in your local computer, use _ssh_ command to connect the Jupyter notebook service of the remote server.  
* -N tells ssh we won’t be running any remote processes using the connection. 
* -f runs ssh in the background, so we don’t need to keep a terminal session running just for the tunnel. 
* -L specifies that we’ll be forwarding a local port to a remote address and port. In this case, we’re forwarding port 8888 on our machine to port 8889 on the remote server.    

Here we use the default port number on local computer, which means at the same time you can not use the Jupyter notebook on your local computer if it also uses default port number. If you want to use local and remote Jupyter notebook at the same time, just choose another port number.  
```shell
[local]$ ssh -N -f -L 8888:localhost:8889 tao@r2d2.arts.kuleuven.be
```
After the execution of this command, you can open your browser and use address localhost:8888 to Jupyter notebook on remote server. But before that, since Jupyter protects remote sessions by token and password, we have to enter the password for any Jupyter session on r2d2, which is __passwd4jupyter__.  
#### Problem
You may periodically get a message saying the file has changed from disk, do you want to overwrite or reload. If you want to block this annoying message, use %autosave 0 command in your ipython code.  
```ipython
%autosave 0
```
Then there would still be an error when you are trying to save the file, saying get a message _Unexpected error while saving file: snippets.ipynb 'module' object has no attribute 'fsync'_. But this seems not affect saving your file. So we just ignore it.
### Installation
In any Python environment (e.g. Python virtual environment in r2d2), use the _pip_ command to install dependent packages. Then you can use command _ipython_ to enter interaction environment of ipython. The usage of ipython console is similar as Python console.  
```shell
$ pip install ipython urllib3 jupyter
...
$ ipython
Python 2.7.14 (default, Feb 12 2018, 15:26:26) 
Type "copyright", "credits" or "license" for more information.

IPython 5.5.0 -- An enhanced Interactive Python.
?         -> Introduction and overview of IPython's features.
%quickref -> Quick reference.
help      -> Python's own help system.
object?   -> Details about 'object', use 'object??' for extra details.

In [1]: 
```
Use comman _jupyter notebook_ will start Jupyter notebook service. It will automatically open your default browser unless you use _--no-browser_ option. The new opened Jupyter web page has the address _localhost:8888_ with the default port 8888 of Jupyter. The page will show the directory where you start Jupyter notebook service. And you can select an ipython file and the browser will open it in a new page.  
```shell
$ jupyter notebook
[I 11:30:01.911 NotebookApp] Serving notebooks from local directory: /home/enzocxt/Projects/QLVL/typetoken_workdir/typetokenQLVL
[I 11:30:01.911 NotebookApp] 0 active kernels
[I 11:30:01.911 NotebookApp] The Jupyter Notebook is running at:
[I 11:30:01.911 NotebookApp] http://localhost:8888/
[I 11:30:01.911 NotebookApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
[I 11:30:02.148 NotebookApp] 302 GET /tree (127.0.0.1) 6.58ms
```