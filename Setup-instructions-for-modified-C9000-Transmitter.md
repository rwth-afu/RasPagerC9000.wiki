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
9. If your transmitter is already set up in the DAPNET Network, you should see the _connected_ indicator and some messages coming in on the black status monitor on the lower side of the webinterface. If not, contract rwth-afu@online.de so that the set up your transmitter
10. You can make a test paging transmission by entering the RIC (Skyper-Number) in the test box followed by a test message. Be aware your Skyper will only display the message, if it is showing a valid time on the home screen. Otherwise you need a running DAPNET connection in order to receive the time signal first.
