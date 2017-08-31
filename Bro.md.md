 ## Description
 From https://www.bro.org/:
 > Bro is a powerful network analysis framework that is much different from the typical IDS you may know.  While focusing on network security monitoring, Bro provides a comprehensive platform for more general network traffic analysis as well. 

 ### Usage
 Security Onion uses Bro to collect session data and file extrations.

 ### Output
 Security Onion uses netsniff-ng to collect full packet capture in the form of pcap files.

 ### Analysis
 Security Onion uses netsniff-ng to collect full packet capture in the form of pcap files.

 ### Performance
 In Security Onion, we compile Bro with [PF_RING](https://github.com/Security-Onion-Solutions/security-onion/wiki/PF_RING) to allow you to spin up multiple Bro instances to handle more traffic.
  
 ### Configuration
 You can configure Bro via bro.local:

  #### local.bro
  Main configuration file is local.bro

  #### intel.dat
  Intel configuration file is intel.dat

 #### Logging
 If you need to troubleshoot Bro, check the log file:
 /nsm/bro/logs/reporter.log
  
 ##### Logs
 Bro logs are stored in `/nsm/bro/logs`.  They are consumed by [syslog-ng](syslog) and stored in [ELSA](ELSA).


##### More Information
For more information about Bro, please see:
[The Bro Network Security Monitor](https://www.bro.org/)