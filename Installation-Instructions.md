**Outbreak-Zville requres python3.6 or higher**

**WINDOWS [7, 8, 10]:**  

**[download](https://github.com/jaggiJ/outbreak_zville/releases/download/v0.21/zville021.exe) self-extracting archive, unpack and run zville021.exe:**  
hash: SHA256: 5c389f702677bc580d7bfdef3d85c42159d1298962f88a737e01e311207b2cd9  

**Alternatively**, if you want to work with source files on windows:
1. [Download](https://www.python.org/downloads/) and install python 3.7.1+ Standard installation is OK.
2. [Download](https://github.com/jaggiJ/outbreak_zville/archive/master.zip) and unzip outbreak_zville using [7zip](https://www.7-zip.org/).
3. Double click __start_zville.py__ to run simulation.

**LINUX:**
```
#git clone https://github.com/jaggiJ/outbreak_zville.git
#cd outbreak_zville
#python3 start_zville.py 
OR 
#sudo chmod +x start_zville.py 
AND
#./start_zville.py
```  
**building python 3.7 from source to run zville:**
```
#sudo apt-get update
#sudo apt-get install libffi-dev libssl-dev
#wget https://www.python.org/ftp/python/3.7.1/Python-3.7.1.tgz
#tar xvzf Python-3.7.1.tar.gz
#cd Python-3.7.1/
#./configure
#make
#git clone https://github.com/jaggiJ/outbreak_zville.git
#cd outbreak_zville
#../python start_zville.py
[...]
If you want to install python3.7 into system as primary or alt python:
#cd ..
#sudo make altinstall (to make it alternative python relative to one already installed)
OR
#sudo make install (to make it your primary python)
```
**virtual environment for outbreak-zville**
```
#sudo apt-get update
#sudo apt-get install --upgrade pip
#sudo pip install virtualenv
#mkdir zville
#cd zville
#git clone https://github.com/jaggiJ/outbreak_zville.git
#virtualenv -p /home/user/Downloads/Python3.7.1/python venv3.7.1
#venv3.7.1/bin/activate
#cd outbreak_zville
#python start_zville.py
[...]
#deactivate
```
Problems with running game ? Report here -> [Installation issues](https://github.com/jaggiJ/outbreak_zville/issues/9)  
or email me jagged93@gmail.com