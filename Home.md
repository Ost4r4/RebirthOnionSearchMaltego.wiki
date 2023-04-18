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

![](https://user-images.githubusercontent.com/128547363/232909799-732589dc-d03d-40b9-a784-f568c75f7efa.png)