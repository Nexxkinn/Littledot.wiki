## Common problems

### Service runs successfully, but DoT doesn't work
You are also required to configure the DNS settings on Windows 10 as an additional step to make it work.

**TL;DR** : Just set DNS address to 127.0.0.1 or 0::1 in your computer ( not router )

1. Open Start.
2. Search for Control Panel, and click the top result to open the experience.
3. Click on Network and Internet.
4. Click on Network and Sharing Center.

5. Click on Change Adapter Settings.
6. Right-click the Wi-Fi or Ethernet adapter that you're using to connect to the internet, and select the Properties option.

**If your network is IPv4:**

7. Select the Internet Protocol Version 4 (TCP/IPv4) option.
Click the Properties button.
8. Select the **Use the following DNS server addresses** option.
9. In the "Preferred DNS server" field, enter this IPv4 address: **127.0.0.1**

**If your network is IPv6:**

7. Select the Internet Protocol Version 6 (TCP/IPv6) option.
8. Select the **Use the following DNS server addresses** option.
9. In the "Preferred DNS server" field, enter this IPv6 address: **0::1**

10. Click OK.
