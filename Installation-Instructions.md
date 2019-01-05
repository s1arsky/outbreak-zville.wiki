**Outbreak-Zville-v0.21+ release version requires python3.6+
current master branch has full python3 compatibility**

**LINUX:**  

```
$git clone https://github.com/jaggiJ/outbreak-zville.git
$cd outbreak_zville
$python3 start_zville.py 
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