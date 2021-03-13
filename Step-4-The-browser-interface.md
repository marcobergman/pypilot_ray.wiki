On the openplotter pypilot User Interface screen, there are two more buttons ‘Browser Control’, and ‘Open’. 'Browser Control' is a toggle, you can switch it on, and it enables the browser interface. 

<p align="center"><img width="70%" src="https://user-images.githubusercontent.com/17980560/110981380-5a9c6080-8367-11eb-8cf5-785f5263cb42.png"/></p>

When you click 'Open', it starts a browser on http://localhost:8080, which is where the browser interface sits.

> Note: on Tinypilot, the interface sits at port :80

In fact, you can also open the browser interface from the machine where you are running your VNC client on. Just type http://10.10.10.1:8080/ and you see the browser interface. 
 
<p align="center"><img width="70%" src="https://user-images.githubusercontent.com/17980560/110981510-8881a500-8367-11eb-8679-792757488941.png"/></p>
 
Sadly, at the moment of writing, the openplotter version of the browser interface is broken, as it shows pypilot Server: Not Connected. This seems to be related to a library incompatibity that can be solved with the following workaround:
```
pip uninstall python-socketio python-engineio
pip install "python-socketio<5"
```


***
[Step 6: The Arduino controller >>>](Step-6-The-Arduino-controller)