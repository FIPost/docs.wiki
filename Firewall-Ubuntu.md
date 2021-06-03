# Creating or editing a Ubuntu Firewall


### Enabling
```sh
sudo ufw enable
```

### Get a list of all active rules
```sh
sudo ufw status
```

##### Response
```
443                        ALLOW       Anywhere                  
80                         ALLOW       Anywhere                  
22                         ALLOW       12.34.56.78              
443 (v6)                   ALLOW       Anywhere (v6)             
80 (v6)                    ALLOW       Anywhere (v6)             
```


