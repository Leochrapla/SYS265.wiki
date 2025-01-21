Today's lab involved the setting up of our environment for the rest of the class. we configured the firewall, AD, workstation, and management server. we created a domain on ad01, that is controlled by the management server. the workstation and the firewall were joined to the domain. the setup followed the same steps as what we did in sys 255 with some exceptions.
useful commands 
GetDnsServerResourceRecord: allows you to get the DNS information from your server. you specify the zone with    -ZoneName, computer name with -ComputerName, and -RRType for the type of record. 

Test-NetConnection -TraceRoute: this is an alternative to simply using tracers. it is more customizable. 

