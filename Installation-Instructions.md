**Outbreak-Zville-v0.21 release version requres python3.6 or higher,  
current master branch has full 2.7+ compatibility**

**WINDOWS [7, 8, 10]:**  

**[download](https://github.com/jaggiJ/outbreak_zville/releases/download/v0.21/zville021.exe) self-extracting archive, unpack and run zville021.exe:**  
SHA256: 5c389f702677bc580d7bfdef3d85c42159d1298962f88a737e01e311207b2cd9  

**Alternatively**, if you want to work with source files on windows:
1. [Download](https://www.python.org/downloads/) and install python 3.7.1+ Standard installation is OK.
2. [Download](https://github.com/jaggiJ/outbreak_zville/archive/master.zip) and unzip outbreak_zville using [7zip](https://www.7-zip.org/).
3. Double click __start_zville.py__ to run simulation.

**LINUX: [currently broken]**

[download](https://github.com/jaggiJ/outbreak_zville/releases/download/v0.21/zville-v021.tar.gz) **stand-alone binary zville-v021.tar.gz**  
SHA256: bf3c3e2ed40c56c80caebc4ebce2b870f6ad32f68fee4a1f0aab60c55f26b042  
```
$wget https://github.com/jaggiJ/outbreak_zville/releases/download/v0.21/zville-v021.tar.gz
$tar -xzfv zville-v021.tar.gz
$cd zville-v021  
$./start_zville**  
```

**Python2.7+ users:**

```
#git clone https://github.com/jaggiJ/outbreak_zville.git
#cd outbreak_zville
#python start_zville.py 
OR 
#sudo chmod +x start_zville.py 
AND
#./start_zville.py
```  
**No correct python version for zville-v0.21?  
build python 3.7 from source:**  

    You can build python3.7 even if you have other python installed.  
    You will install it with #sudo make altinstall, and then use command python3.7 to call this version.
    If that will be your only python on system then use #sudo make install, instead.  

```
#sudo apt-get update
#sudo apt-get install libffi-dev libssl-dev
#wget https://www.python.org/ftp/python/3.7.1/Python-3.7.1.tgz
#tar xvzf Python-3.7.1.tar.gz
#cd Python-3.7.1/
#./configure
#make
#sudo make altinstall
#git clone https://github.com/jaggiJ/outbreak_zville.git
#cd outbreak_zville
#python3.7 start_zville.py  
```
if `$python3.7` doesn't work after build, try...  
`$sudo cp libpython3.7m.so.1.0 /usr/lib`  

**Run zville system independent ?  
Virtual environment for outbreak-zville**
```
#sudo apt-get update
#sudo apt-get install --upgrade pip
#sudo pip install virtualenv
#mkdir zville
#cd zville
#git clone https://github.com/jaggiJ/outbreak_zville.git
#virtualenv -p python3.7 venv3.7.1
#venv3.7.1/bin/activate
#cd outbreak_zville
#python start_zville.py
[...]
#deactivate
```
Problems with running simulation ? Report here -> [Installation issues](https://github.com/jaggiJ/outbreak_zville/issues/9)  
or email me jagged93@gmail.com