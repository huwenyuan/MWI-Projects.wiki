####1. Log for Switchover

**1) Basestation Ready:**

   `"$$$$$ BS READY:"`

   `"Basestation Zc046TAD:zone1 failure status changed to false"`

**2) Switchover finished:**

   `"Switchover process status changed from 4 to 0"`

**3) AB Switch scheme finish**

   `"AB Switch scheme return SUCCESS"`

   `"Switchover process status changed from 3 to 4"`

**4) Receive Switchover Request from Peer**

   `"Received Switchover request: Basestation Failure from Peer Server"`

   `"Switchover process status changed from 0 to 3"`

   `"Switchover process (Basestation Failure) started"`
   
**5) Basestation failure**

   `"Basestation Zc046TAD:zone1 failure status changed to true"`

**6) Auto Switchover triggered**

   `"Basestation Zc003TAW:zone1 failure , Auto Switchover will be triggered"`

   `"Switchover process status changed from 0 to 1"`

**7) Basestation failure reaches threshold**

   `"Basestation failure threshold is reached: 5"`

**8) Control Center activated**

   `"Publish Control Center Activated event: 1"`

   `"Current server is the active server"`

   `"Control Center changed"`
   
####2. Trap

**1) Receiving trap**

   `"Received Trap [null]: ID=xxxxx, fromatLine=...."`

**2) Equipment status changed on trap**

   `"Equipment xxxxxx status changed to 3"`      -- 3 is Major Alarm
   
####3. Database Update

**1) Receive data change request**

   `"Received request: ChangeDataList"`
   
####4. Client Login

**1) Retrive latest alarms**

   `"******* TOTAL alarm: 3558, returned: 1000"`

##Cannot connect to NMS Server from NMS Client
The NMS server is running on VMware. When starting NMS client, got error "Error occurred on connection creation [192.168.21.61:42544]. - cause: java.net.ConnectException: Connection timed out: connect"

The reason is when copy VM machine from one place to another place, it will create a new network interface. For example, previously the NIC is eth1, after copy the VM machine, it uses eth2 as active NIC. But in `/etc/sysconfig/iptables`, still configured as eth0:  
    `-A INPUT -i eth0 -j ACCEPT`  
change it to:  
    `-A INPUT -i eth2 -j ACCEPT`  
The problem solved.


