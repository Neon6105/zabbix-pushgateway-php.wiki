## Zabbix Pushgateway (via PHP)  
The Zabbix Pushgateway (PHP) is an intermediary between Zabbix and push-based systems where no native connections exist.  
  
In most cases, this pushgateway submits data to the Zabbix API using the [history.push](https://www.zabbix.com/documentation/current/en/manual/api/reference/history/push) method.  
  
Note: This is very much a "work in progress" and is not considered production-ready. It has been tested, and is is good working condition, but I (Neon6105) am a subpar PHP developer and should not be trusted with critical systems :)  
  
## Supported Methods  
[[CSV]]  
[[InfluxDB Line Protocol|InfluxDB]]  
[[JSON]]  