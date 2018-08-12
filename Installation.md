## 2. Installation

As this section **is explained at** `README.md` file, let me just do a *copy/pate* of its contents ;)


***

As usual, you have the [pip](https://pypi.org/project/pip/) mode or the 
[easy install](https://setuptools.readthedocs.io/en/latest/easy_install.html) methods:

*The commands for *Windows* are the same but without `sudo`*

### *Installing via PyPi (pip)*

+ In some Linux systems, *pip* is not directly available in command line, so we have two options:
    
    *Installing pip for Python 3* (assuming that you **already have Python 3 installed**): 
    ```bash
    ## DEBIAN SYSTEMS ##
    sudo apt update && sudo apt upgrade
    sudo apt-get install python3-pip
    ```
    ```bash
    ## CENTOS ##
    sudo yum install python34-setuptools
    sudo easy_install pip
    ```

+ Installing [pyGle](https://github.com/Javinator9889/pyGle):
    
    Once you did what said before, now you are able to install [pyGle](https://github.com/Javinator9889/pyGle)
    ```bash
    #### USING PIP ####
    sudo pip3 install g-pyGle
  
    ## If pip3 is not available ##
    sudo pip install g-pyGle
  
    ## Via Python 3 ##
    sudo python3 -m pip install g-pyGle

    ## Without admin permissions ##
    pip3 install -U g-pyGle 
    OR
    python3 -m pip install -U g-pyGle
    ```

### *Installing via easy install*

+ Basically, we will install *Python 3* on our systems, and then we will be able to install [pyGle](https://github.com/Javinator9889/pyGle):
    
    + [Windows](https://realpython.com/installing-python/#windows)
    + [Linux (all systems)](https://realpython.com/installing-python/#linux)
    + [MacOS](https://realpython.com/installing-python/#macos-mac-os-x)
    + [iOS](https://realpython.com/installing-python/#ios-iphone-ipad)
    + [Android](https://realpython.com/installing-python/#android-phones-tablets)
    
+ Now, we can install [pyGle](https://github.com/Javinator9889/pyGle) as follows:
    ```bash
    #### USING EASY INSTALL ####
    git clone https://github.com/Javinator9889/pyGle.git
    cd pyGle
    sudo python3 setup.py install
    ```

[<<< Previous page](https://github.com/Javinator9889/pyGle/wiki/Motivation) - [Next page >>>](https://github.com/Javinator9889/pyGle/wiki/Start-scrapping)