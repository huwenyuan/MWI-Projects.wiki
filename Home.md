##IP Address Redirect
Goal: redirect ip address 192.168.11.1 to local ip address 192.168.2.192

1) use command `netsh int ip sh int` to find interface idx. For example, the result is
```
Idx     Met         MTU          State                  Name
---  ----------  ----------  -------------  ---------------------------
  1          50  4294967295  connected      Loopback Pseudo-Interface 1
 13          25        1500  connected      LAN2
```
2) Exec `netsh int ip add addr <IDX> <IP>/32 st=ac`. The <IP> is the ip address to be redirected (192.168.11.1).
   `st=ac` means the IP address you are adding to the interface adapter will automatically disappear upon the next boot of the system. If you need to keep the changes, then change the argument to st=persistent.

3) To delete the rule, use command `netsh int ip delete addr <IP>`
