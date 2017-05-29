# Change DNS settings in Windows

Open Control Panel > Click Network and Internet > Network and Sharing Center > Click Change Adapter Settings.

Select the connection for which you want to configure Stratofortress.

For example:

To change the settings for an Ethernet connection, right-click Local Area Connection, and click Properties.
To change the settings for a wireless connection, right-click Wireless Network Connection, and click Properties.
If you are prompted for an administrator password or confirmation, type the password or provide confirmation.

Select the Networking tab. Under This connection uses the following items, click Internet Protocol Version 4 (TCP/IPv4), and then click Properties.

Click Advanced and select the DNS tab. If there are any DNS server IP addresses listed there, write them down for future reference, and remove them from this window.  Click OK.

Replace those addresses with the IP addresses of the Stratofortress nameserver, along with Google Public DNS for redundancy: 162.243.3.47 and 8.8.4.4.

Restart the connection you selected above.

Adapted from <http://www.thewindowsclub.com/how-to-change-dns-settings-in-windows-7-vista>