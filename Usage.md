The tool can be used for both TCP and UDP protocols. By default it runs a TCP listener on port 1080, a UDP listener on port 1081 and a second TCP listener on port 1082 used for internal communication between the proxy component and the GUI. A new proxy can be started in the main menu via the 'Start new proxy' button.

![](https://user-images.githubusercontent.com/23553288/62642227-1975dc00-b8fa-11e9-8635-149d4fb3c602.png)

If the specified TCP/UDP ports are available, the proxy is established and listening for connections. 

As soon as there are packets traversing the proxy, the streams are displayed in either the TCP streams or the UDP streams tab with the information identifying the streams. 
Right-clicking the streams enbales the user to open the stream to view its contents. Opening the stream displays the packets in an order as well as their contents in hex and ASCII:

![](https://user-images.githubusercontent.com/23553288/62642228-1975dc00-b8fa-11e9-88ed-5e7cfc8d033e.png)

The client packets can be sent to the Repeater tab by right-clicking and selecting the "Send to repeater" option. The contents of the packet can be modified by the user and sent to the server. This functionality does not yet work for UDP packets.

![](https://user-images.githubusercontent.com/23553288/62642219-1844af00-b8fa-11e9-88df-ce275e216500.png)

To use the proxy for proxy-unaware clients, it is necessary to inject a DLL into the target process to hook the sending/receiving functions. This can be done via the 'Inject proxy DLL' button via the Main menu and selecting a process to inject, the proxy listener, and whether it's TCP or UDP traffic. Both TCP and UDP support is currently in beta!

![](https://user-images.githubusercontent.com/23553288/62642224-18dd4580-b8fa-11e9-9e22-bdd0b8e6370c.png)

Once the DLL is injected, the corresponding protocol data is sent to the proxy for modification.

In terms of intercept capabilities, the proxy supports two modes:
	- Local stream intercept.
	- Global intercept.
	
The local interception can be applied on an already established stream by opening the stream and clicking the 'Toggle intercept' button in the lower left corner. When the intercept is on, every new packet in the selected stream will first be sent to the user for modification. The packet can then be sent to the server via the 'Send packet' button.

The global intercept can be enabled via the "Toggle global intercept" button from the Main menu. The global intercept allows the interception of streams before they're established and is enabled for all present and upcoming connections. Intercepted packets are displayed in the correspondent UDP or TCP tab under a new entry:

The proxy supports the use of Python script for processing and modifying packets automatically. By right-clicking on the proxy entry in the Main window and selecting the Manage scripts option, a new Script manager window is opened.

![](https://user-images.githubusercontent.com/23553288/62642226-1975dc00-b8fa-11e9-8548-cf9a08a68b42.png)

In the new Script manager window, new Python scripts can be added and removed. The proxy will execute the scripts in the specified order, returning the bytes to be sent to the server.

![](https://user-images.githubusercontent.com/23553288/62642221-18dd4580-b8fa-11e9-96b8-88331e7bffd4.png)