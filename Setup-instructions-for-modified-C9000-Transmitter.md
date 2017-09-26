1. Buy the connector for the power connection
As example look here: https://www.reichelt.de/SUB-D-Mischkontakte/2/index.html?ACTION=2&LA=2&GROUPID=7422
2. Solder the connector and Supply 24-25 V DC with minimum 3 Ampere
3. Connect a network with DHCP enabled to the RJ45 jack at the backplane of the C9000.
4. Connect an antenna or a 50 Ohm dummy load to the RF-output.
5. Power up the C9000. The _Alarm_ should turn off after some seconds.
6. On your DHCP-Server (Router, FritzBox or whatever) find out, which IP was assigned to the Raspberry Pi inside the C9000.
7. Open a browser and navigate to http://_TheIPyoufoundoutinStep6_:8073 . Example: http://192.168.178.3:8073
8. You should see the Unipager Webinterface. Example:
![Unipager Webinterface](https://www.afu.rwth-aachen.de/images/stories/projekte/unipager/uni_webinterface.png)
9. If your transmitter is already set up in the DAPNET Network, you should see the **CONNECTED** indicator enabled and some messages coming in on the black status monitor on the lower side of the webinterface. If not, contract rwth-afu@online.de so that they set up your transmitter.
10. You can make a test paging transmission by entering the RIC (Skyper-Number) in the test box followed by a test message. Be aware your Skyper will only display the message, if it is showing a valid time on the home screen. Otherwise you need a running DAPNET connection in order to receive the time signal first.
11. The output power can be modified. Two steps are needed:
11.1 In the UniPager-Webinterface, select the desired output power on the pull-down-menu and press _Save Config_.
There are two values. The bigger one is the power the C9000 thinks is coming out of the not-existing original power amplifier. The smaller one is the actual output power at the C9000 RF out port.
11.2 On the C9000 Front panel, goto Menu -> Operate -> Outp pwr . Set the bigger value that corresponds to the selection you made on the UniPager Webinterface. Leave the menu and save your settings.
The new fake output power will be displayed on the C9000. The _Alarm_ LED should turn off. If not, there is an error in this config step.
12. The C9000 does not transmit, if the _Alarm_ LED is on. Goto Menu -> View -> Alarms and check what is the problem.
