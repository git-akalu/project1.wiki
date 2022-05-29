# Create:                                                
PS> python -m venv _venv_           __       ( _venv_  you can name it any)     

$ python3 -m venv venv                                      

# Activate:
PS> venv\Scripts\Activate.ps1

$ source venv/bin/activate

# Deactivate:
(venv) PS> deactivate


(venv) $ deactivate

Why virtual env: 
Python lacks dependency management and installing packages using PIP will place the non standard packages in a site-packages, which is base python installation.  

"Technically, Python comes with two site-packages folders:

purelib/ should contain only modules written in pure Python code.
platlib/ should contain binaries that aren’t written in pure Python, for example .dll, .so, or .pydist files.
You can find these folders in different locations if you’re working on Fedora or RedHat Linux distributions.

However, most operating systems implement Python’s site-packages setting so that both locations point to the same path, effectively creating a single site-packages folder.

You can check the paths using sysconfig:"

Python, R., 2022. Python Virtual Environments: A Primer – RealPython. [online] Realpython.com. Available at: <https://realpython.com/python-virtual-environments-a-primer/> [Accessed 29 May 2022].

