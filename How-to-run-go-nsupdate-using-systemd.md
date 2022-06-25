You may want to run go-nsupdate as a systemd service. This example secures the service by running it as a dynamic user and write-protects the file system.

`/etc/systemd/system/go-nsupdate.service`:
~~~
[Unit]                                                                                                                                                       
Description=Run go-nsupdate                                                                                             
                                                                                                                        
[Service]                                                                                                               
EnvironmentFile=/etc/go-nsupdate.conf                                                                                   
ExecStart=/usr/local/bin/go-nsupdate \                                                                                  
  --tsig-algorithm=${TSIG_ALGORITHM} \                                                                                  
  --tsig-name=${TSIG_NAME} \                                                                                            
  --interface=${GO_NSUPDATE_INTERFACE} \                                                                                
  --interface-family=${GO_NSUPDATE_INTERFACE_FAMILY} \                                                                  
  --watch \                                                                                                             
  ${GO_NSUPDATE_NAME}                                                                                                   
                                                                                                                        
DynamicUser=yes                                                                                                         
ProtectSystem=strict                                                                                                    
                                                                                                                        
Restart=always                                                                                                          
                                                                                                                        
[Install]                                                                                                               
WantedBy=network.target
~~~

The above example service uses a configuration file `/etc/go-nsupdate.conf`, which may look like this:
~~~
TSIG_ALGORITHM="hmac-sha512"                                                                                                              
TSIG_SECRET="lTxVjYIeckhwMZX8Qlv+one4nOQ7sT+Yq+xQq158gPHn7u3qTLGxK5l3IfbzaUDPlJlG0BxC5hrHiDWSfYiGoQ=="                                                                               
TSIG_NAME="someexample.dyn.example"                                                                                   
GO_NSUPDATE_INTERFACE="ens3p0"                                                                       
GO_NSUPDATE_INTERFACE_FAMILY="ipv6"                                                         
GO_NSUPDATE_NAME="someexample.dyn.example" 
~~~

To secure the configuration and run the service:
~~~
chmod 0600 /etc/go-nsupdate.conf
systemctl daemon-reload
systemctl enable go-nsupdate.service
systemctl start go-nsupdate.service
~~~