# Log of interesting discoveries

30/3/2022 19:00
```
IPv6 tunnel disabled
Account 1 IPv4 only
Account 2 IPv4 + 1Pv6
```

On the morning of 30-March, I set the phone to Prefer IPv4 and rebooted.

Both accounts registered. However, in the evening I found
that account 1 was no longer registered. I left it
for 30 minutes and checked again. It was still unregistered.
I checked the ITSP's status page on the web and no outages
were listed.

I set the phone to IPv4 Only and rebooted. Both accounts now registered.
The following morning both accounts were still registered.

Either the ITSP had an outage, or there is a bug in Prefer IPv4 mode which
takes several hours to manifest. Unfortunately I have no packet logs for this.

---
31/3/2022 11:55

Set the phone to Prefer IPv4 mode.

---
31/3/2022 20:00

The phone showed no signs of either account unregistering since Prefer IPv4 mode was set at 11:55 today.

Started a packet capture with the phone in Prefer IPv4 mode.
Left it running overnight.

---
1/4/2022 10:30

The phone was still registered for both accounts.

Checked the packet capture.  No sign of any lack of response from the SIP server.

---
3/4/2022 09:43

No signs of any problems in the last 3 days.  I've set the phone
to send log messages at the INFO level to my computer as well as capturing
all the packets to and from the phone. This monitoring has probably made any
bugs inactive.

---
10/4/2022 12:54

Phone is still in Prefer IPv4 mode.

I noticed today that the phone was randomly showing
both accounts were not registered.
I pinged the phone and it did not respond. It recovered after 10 seconds.
This could be a problem with DHCP.

I set the phone to IPv4 Only mode.

