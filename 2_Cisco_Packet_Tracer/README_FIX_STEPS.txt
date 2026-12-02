===========================================================================
 DATA CENTER PROJECT (Packet Tracer) - HOW TO APPLY THE FIXES
 Enterprise Data Center Network - Advantage Pro Private Limited internship
===========================================================================

Files in this folder
   DATA CENTER PROJECT (original).pkt     your file, unchanged
   DATA CENTER PROJECT (server IPs).pkt   START FROM THIS ONE - already fixed:
                                          * 4 server IPs + ADMIN PC 1 (.13)
                                          * R1 Gi0/0 enabled, 192.168.1.2/24
                                          * INTERNET-FIREWALL cable changed to
                                            cross-over (both red links fixed)
   scripts\01 ... 12                      copy-paste configuration per device

Open "DATA CENTER PROJECT (server IPs).pkt", then File > Save As...
   "DATA CENTER PROJECT (final).pkt"

---------------------------------------------------------------------------
WHAT WAS WRONG / MISSING IN THE ORIGINAL FILE
---------------------------------------------------------------------------
 1. No device had a hostname (all were "Switch", "Router", "ciscoasa").
 2. No passwords, no banner, no SSH on any device.
 3. HR PC 3 is plugged into HR switch port Fa0/5, but only Fa0/2-Fa0/4
    were in VLAN 10, so HR PC 3 was in VLAN 1 and could not reach anyone.
 4. DIST SWITCH 1 Fa0/4 (Finance) and DIST SWITCH 2 Fa0/2 (Sales) were not
    configured as trunks (they only worked by auto-negotiation).
 5. The four servers had NO IP address and were plugged straight into
    DIST SWITCH 2 (no server room / server switch as in the team design).
 6. Router Gi0/0 (link to the firewall) was shut down with no IP.
 7. No RSTP, no EtherChannel, no HSRP - and no redundant links at all.
 8. Display-name typo: "DISTRUBUTION SWITCHE 2".
 9. INTERNET-FIREWALL link was red: a straight-through cable joined two
    switch-type (MDI-X) ports - it must be a copper cross-over cable.

---------------------------------------------------------------------------
THE FIXED DESIGN (same as in the report and the team design images)
---------------------------------------------------------------------------
 VLAN 10 HR        192.168.10.0/24   gateway 192.168.10.1 (HSRP virtual IP)
 VLAN 20 ADMIN     192.168.20.0/24   gateway 192.168.20.1  + SERVER VLAN
 VLAN 30 FINANCE   192.168.30.0/24   gateway 192.168.30.1
 VLAN 40 SALES     192.168.40.0/24   gateway 192.168.40.1
 VLAN 50 IT        192.168.50.0/24   gateway 192.168.50.1
 VLAN 60 GUEST     192.168.60.0/24   gateway 192.168.60.1
 VLAN 99 NATIVE    (native VLAN on every trunk, no IP)
 VLAN 100 TRANSIT  10.0.0.0/29  R1 .1, DIST-SW1 .2, DIST-SW2 .3, virtual .4
 R1 Gi0/0 192.168.1.2/24  <->  FIREWALL inside 192.168.1.1/24

 DATA CENTER / SERVER ROOM (VLAN 20)
   SERVER SWITCH (2960-24TT, hostname SERVER-SW, mgmt 192.168.20.6)
   LINUX SERVER     192.168.20.10   SERVER-SW Fa0/1
   WEB SERVER       192.168.20.20   SERVER-SW Fa0/2
   DATABASE SERVER  192.168.20.30   SERVER-SW Fa0/3
   BACKUP SERVER    192.168.20.40   SERVER-SW Fa0/4
   SERVER-SW Gi0/1  <-- trunk -->  DIST SWITCH 2 Fa0/5
   ADMIN PC 1 moved from 192.168.20.10 to 192.168.20.13 (was a clash
   with the Linux server). ADMIN PC 2 = .11, ADMIN PC 3 = .12.

 DIST-SW1 = HSRP ACTIVE (priority 110) + RSTP ROOT BRIDGE (priority 4096)
 DIST-SW2 = HSRP STANDBY (priority 100)
 DIST-SW1 Gi0/1-2 <-> DIST-SW2 Gi0/1-2 = EtherChannel Port-channel 1 (LACP)

 Passwords used everywhere:  enable secret / console / SSH user admin
                             Cisco@123

---------------------------------------------------------------------------
STEP 1 - ADD TWO CABLES (EtherChannel + redundancy)
---------------------------------------------------------------------------
 Connections (lightning icon) > Copper Cross-Over:
   DIST SWITCH 1  GigabitEthernet0/1  <->  DIST SWITCH 2  GigabitEthernet0/1
   DIST SWITCH 1  GigabitEthernet0/2  <->  DIST SWITCH 2  GigabitEthernet0/2

---------------------------------------------------------------------------
STEP 2 - BUILD THE DATA CENTER / SERVER ROOM (as in the team design image)
---------------------------------------------------------------------------
 a) Delete the 4 cables between DIST SWITCH 2 (Fa0/5-Fa0/8) and the servers
    (click the Delete tool "X", then click each cable).
 b) Switches > 2960 : place one 2960-24TT next to the servers.
    Click it > Config tab > Display Name:  SERVER SWITCH
 c) Copper Straight-Through cables:
      LINUX SERVER    FastEthernet0  ->  SERVER SWITCH FastEthernet0/1
      WEB SERVER      FastEthernet0  ->  SERVER SWITCH FastEthernet0/2
      DATABASE SERVER FastEthernet0  ->  SERVER SWITCH FastEthernet0/3
      BACKUP SERVER   FastEthernet0  ->  SERVER SWITCH FastEthernet0/4
 d) Copper Cross-Over cable (the trunk to the server room):
      DIST SWITCH 2 FastEthernet0/5  ->  SERVER SWITCH GigabitEthernet0/1
 e) (optional) Place -> Note / rectangle around the switch and servers with
    the text "DATA CENTER / SERVER ROOM".
 f) Fix the display-name typo: click "DISTRUBUTION SWITCHE 2" > Config >
    Display Name: DISTRIBUTION SWITCH 2

---------------------------------------------------------------------------
STEP 3 - PASTE THE SCRIPTS (in this order)
---------------------------------------------------------------------------
 For each device: click it > CLI tab > press Enter > paste the whole file
 (Ctrl+V). Wait until the prompt returns before pasting the next one.

   01_R1_Edge_Router.txt   -> ROUTER
   02_CORE-SW.txt          -> CORE SWITCH
   03_DIST-SW1.txt         -> DISTRIBUTION SWITCH 1
   04_DIST-SW2.txt         -> DISTRIBUTION SWITCH 2
   05_HR-SW.txt            -> HR DEPT SWITCH
   06_ADMIN-SW.txt         -> ADMIN DEPT SWITCH
   07_FIN-SW.txt           -> FINANCE DEPT SWITCH
   08_SALES-SW.txt         -> SALES DEPT SWITCH
   09_IT-SW.txt            -> IT DEPT SWITCH
   10_GUEST-SW.txt         -> GUEST DEPT SWITCH
   11_SERVER-SW.txt        -> SERVER SWITCH (the new one)
   12_FW_ASA.txt           -> FIREWALL

 Notes
 * The line "1024" answers "How many bits in the modulus". If the prompt
   is still waiting, type 1024 and press Enter.
 * Paste a script only ONCE. Afterwards "enable" asks for Cisco@123.
 * If the router says "% Invalid input" on "no interface Gi0/1.10" etc.,
   remove each sub-interface manually:
       interface GigabitEthernet0/1.10
        no ip address
        shutdown
 * If "standby" or "channel-group" is not accepted, your Packet Tracer is
   too old for HSRP/LACP on the 3560. Install the current free Packet
   Tracer (8.2.x) from Cisco Networking Academy, open the file there and
   paste again.

---------------------------------------------------------------------------
STEP 4 - CHECK THE IP ADDRESSES (already done in the "server IPs" file)
---------------------------------------------------------------------------
 Click each device > Desktop > IP Configuration (Static) and confirm:
   LINUX SERVER     192.168.20.10   255.255.255.0   gateway 192.168.20.1
   WEB SERVER       192.168.20.20   255.255.255.0   gateway 192.168.20.1
   DATABASE SERVER  192.168.20.30   255.255.255.0   gateway 192.168.20.1
   BACKUP SERVER    192.168.20.40   255.255.255.0   gateway 192.168.20.1
   ADMIN PC 1       192.168.20.13   255.255.255.0   gateway 192.168.20.1

STEP 5 - (optional) GUEST WI-FI for the Tablet / Smartphone
   Cable: Wireless Router0 "Internet" port -> GUEST DEPT SWITCH Fa0/5
   Wireless Router0 > GUI > Setup: Internet Connection = Static IP
        IP 192.168.60.20  mask 255.255.255.0  gateway 192.168.60.1
        (keep LAN 192.168.0.1 + DHCP enabled)  > Save Settings
   Wireless tab: SSID GUEST-WIFI ; Security WPA2 Personal, key Guest@1234
   Tablet / Smartphone > Config > Wireless0: SSID GUEST-WIFI, WPA2-PSK,
        key Guest@1234, IP configuration DHCP.

STEP 6 - WAIT ~30 s (or press "Fast Forward Time" a few times) so STP,
         LACP and HSRP converge, then SAVE THE FILE.

---------------------------------------------------------------------------
STEP 7 - TESTS (the report shows the EXPECTED output of each one)
---------------------------------------------------------------------------
 Run the same commands and check that your output matches the figure.
 If your examiner wants real screenshots, take them with Win+Shift+S and
 paste each one over the matching expected-output image in Word.
 Keep "Pass" in the test tables only when you see the expected result.

  Report figure Device / place          Command or action                       You should see
  ------------- ---------------------   -------------------------------------   ------------------------------
  Fig. 4.4      Whole workspace         compare with the layout drawing         all links green
  Fig. 5.14     DIST-SW1 CLI            show vlan brief                         VLANs 10-60, 99, 100 active
  Fig. 5.15     DIST-SW1 CLI            show interfaces trunk                   Fa0/1-4 + Po1 trunking, native 99
  Fig. 5.16     DIST-SW1 CLI            show ip interface brief                 Vlan10 ... Vlan60, Vlan100 up/up
  Fig. 6.3      HR PC 1 Command Prompt  ping 192.168.10.1                       replies
  Fig. 6.6      HR PC 1 Command Prompt  ping 192.168.20.13 (ADMIN PC 1)         replies (inter-VLAN)
                                        ping 192.168.30.10 , ping 192.168.20.20 (WEB SERVER)
  Fig. 6.8      DIST-SW1 CLI            show spanning-tree vlan 10              "This bridge is the root"
  Fig. 6.9      CORE-SW CLI             show spanning-tree vlan 40              Fa0/2 Altn BLK
                then RSTP TEST:  SALES PC 1:  ping -t 192.168.10.10
                                 DIST-SW1:    interface port-channel 1
                                              shutdown
                                 CORE-SW:     show spanning-tree vlan 40  -> Fa0/2 Desg FWD
                                 (ping keeps replying)  afterwards on DIST-SW1: no shutdown
  Fig. 6.11     DIST-SW1 CLI            show etherchannel summary               Po1(SU) Gi0/1(P) Gi0/2(P)
  Fig. 6.12     ETHERCHANNEL TEST:      DIST-SW1: interface gi0/2 / shutdown
                                        show etherchannel summary               Po1 still (SU) with Gi0/1
                                        (afterwards: no shutdown)
  Fig. 6.14     DIST-SW1 and DIST-SW2   show standby brief                      DIST-SW1 Active, DIST-SW2 Standby
  Fig. 6.15     HSRP TEST:  HR PC 1:    ping -t 192.168.10.1
                            DIST-SW1:   interface vlan 10 / shutdown
                            DIST-SW2:   show standby brief                      group 10 = Active, ping continues
                            (afterwards on DIST-SW1: no shutdown -> Active again)
  Fig. 6.17     DIST-SW1 CLI            show ip ssh                             SSH Enabled - version 2.0
  Fig. 6.18     IT PC 1 Command Prompt  ssh -l admin 192.168.50.2               Password: Cisco@123 -> DIST-SW1#
  Fig. 6.19     HR PC 1 Command Prompt  ping 192.168.1.1                        replies from the firewall
  (servers)     WEB SERVER Command Prompt  ping 192.168.20.1 and ping 192.168.10.10   replies

 Finally: File > Save.  Hand in "DATA CENTER PROJECT (final).pkt" together
 with the report.
===========================================================================
