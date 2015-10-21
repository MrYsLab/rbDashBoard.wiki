1. Open a console window and CD to the directory where you unpacked rbDashBoard. Make sure that redbot.py is executable. If not change the files permissions. 
1. Plug your RedBot into your computer, and then type the following in the console:
```
./redbot.py
```
or
```
python3 redbot.py
```
To see a full list of command options type:
```
python3 redbot.py -h
```
The command line options are:
```
usage: redbot.py [-h] [-comport COM] [-wait WAIT] [-ipAddr IP_ADDR]
                 [-ipPort IP_PORT] [-handshake HANDSHAKE]

optional arguments:
  -h, --help            show this help message and exit
  -comport COM          Arduino COM port
  -wait WAIT            Arduino wait time
  -ipAddr IP_ADDR       Arduino IP Address (WiFly)
  -ipPort IP_PORT       Arduino IP port (WiFly)
  -handshake HANDSHAKE  IP Device Handshake String (WiFly)


```

After starting redbot.py, your browser should open to the rbDashBoard page. For information on using the rbDashBoard web page, click [here](https://github.com/MrYsLab/rbDashBoard/wiki/Using-rbDashBoard).

**IMPORTANT NOTE:** rbDashBoard uses the Python webbrowser package to open up the dashboard web page. There is a known bug in Google Chrome that will send warning and error messages to the console when the browser is opened using this package. These warnings can be safely ignored.


