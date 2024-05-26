Introduction:
This document is about setting up the SCATS network. It is assumed that the reader is familiar with the installation process of SCATS.

Work Plan:
We aim to establish communication between the controller and the server, on which the Central Manager and Region software are installed. Then, we will connect to the controller using client computers with SCATS Access software installed.

Step 1 – Preparing SCATS on the Server:
In the first step, install the SCATS Central Manager and SCATS Region programs on the server computer.

Step 2 – Connecting the MOXA Hardware:
Connect the MOXA to the controller and the network.

Step 3 – Configuring MOXA:
Install the NPORT software on the server. This software is used for configuring the MOXA device.
Open NPORT:
![image](https://github.com/parineh/SCATS_Connection/assets/88362316/db11430c-5e29-46a6-8a47-5dcf5dd9e2a8)

Go to the Configuration section and click Search at the top of the page.



As a result, the network-connected MOXA is identified and added to the list by clicking OK or after a timeout.

Now, by clicking on each identified MOXA, we enter its configuration page. In this page, there are multiple tabs, but we only change the specified settings.
First, go to the Network tab:

In the first field, you can change the device's IP address. Here, we changed the device's old IP, which was 192.168.127.254, to the new desired IP, 192.168.2.250.

Next, go to the Serial tab and click on the desired MOXA. To modify the Serial setting parameters, you need to select the Modify option (check it):

In this window, set the Baud rate parameter to 300; other options remain unchanged. You can also assign a virtual name (Alias name) to the port. Close this window by clicking OK. These changes are made to establish communication between MOXA and the controller.

Now, go to the Com Mapping section. Here, you can add the desired MOXA to the list by clicking the Add button:

Click OK to add this MOXA to the list. Then, by clicking on its name in the Com Mapping section, make changes in two tabs in the new window.
This means that we want NPORT to map any data received from IP 192.168.2.250 to the desired COM port. Also, configure the Baud rate settings for the chosen port.

First, in the Basic setting tab, specify the COM port number:

This port and the baud rate value, set in the next section, will be used in SCATS Access software as the input data port and baud rate. Next, in the Serial setting tab, set the Baud rate value:

Then, select Apply to save the settings.

Step 4:
Next, install SCATS Access on the USER computers.

Step 5:
In the next step, turn on the controller and connect MOXA to it, with the other end of MOXA connected to the network.
Install the NPORT software on the SERVER and configure it. The IP addresses of the receivers should be registered on the server.
In the SCATS software, change the IP addresses of the Region and Central Manager in SCATS Access.

