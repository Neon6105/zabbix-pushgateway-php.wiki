## InfluxDB Line Protocol  
Push InfluxDB Line Protocol to Zabbix  
  
### Content Overview: the /api/v2/write/ directory
| Item  | Description  |  
| ----  | ----  |  
| functions.php    | InfluxDB-specific functions. Used by index.php and (future) custom processors. |  
| index.php        | Default processor for InfluxDB |  
  
### Sample Environment  
  - Base URL: https://zabbix.exmple.com  
  - Directory: /push/  
  - Device Profile: moon  
  
### Sample Data  
weather,host=station5,location=us-midwest temperature=82 1465839830100400200  
  
### Web Server Settings  
1. Configure your web server to silently rewrite /api/v2/write to /api/v2/write/index.php
  In the example above, the rules for Apache2 and Nginx should be:  
< Example : Apach2 >  
```
RewriteEngine On
RewriteRule "^/push/api/v2/write$" "/push/api/v2/write/index.php" [PT]
```  
< Example : nginx >  
```
location ~ /push/api/v2/write {
    rewrite ^/push/api/v2/write$ /push/api/v2/write/index.php break;
}
``` 

### Zabbix Setup  
1. Create a new host in Zabbix and set the "Host name" to match the value of the "host" field from the data point. In the example above, the hostname should be "station5".  
1. Create an item for each field in the data point's fieldset. In the example above, the keys should be:
    - temperature  
  
Note: If you are including the measurement prefix (see Device Setup) in the example above, the keys should be:
    - weather.temperature  
  
### Device Setup  
Server: zabbix.example.com  
Port: 443  
Protocol: HTTPS  
API Path Prefix: push  
  
Note: To include the measurement as a dotted prefix to each key, set:
Organization: profile  
Bucket: measurement  
  
### Further Reading  
https://docs.influxdata.com/influxdb/v2/reference/syntax/line-protocol/