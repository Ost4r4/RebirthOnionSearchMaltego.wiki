Install the necessary libraries
```
pip3 install maltego-trx
pip3 install re
pip3 install urllib3
pip3 install BeautifulSoup
```
Start a new project with Maltego-TRX. This will create a new_project directory in your home
```
maltego-trx start new_project
```
Download ROSM (RebirthOnionSearchMaltego)
```
git clone https://github.com/Ost4r4/RebirthOnionSearchMaltego.git
```
Move the script to the directory specific to Maltego-TRX
```
mv RebirthOnionSearchMaltego/RebirthOnionSearchMaltego.py new_project/transforms/RebirthOnionSearchMaltego.p
```
Start Maltego
```
maltego
```
Click on "New Local Transform"

