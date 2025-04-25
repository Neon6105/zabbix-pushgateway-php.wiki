## Arbitrary JSON  
Push arbitrary JSON to Zabbix  
  
### Content Overview: the /json/ directory  
| Item  | Description  |
| ----  | ----  |
| functions.php    | JSON-specific functions. Used by index.php and custom processors. |
| index.php        | Default processor for JSON. Loads profiles from json.php and jsonprofiles.php |
| json.php         | Pre-compiled list of known JSON profiles. Designed to simplify setup. |
| jsonprofiles.php | User created list of custom JSON profiles. Not distributed. |
| <others files>   | Custom processors for devices with complex JSON that canno be handled by index.php |
  
### Sample Environment  
  - Base URL: https://zabbix.exmple.com  
  - Directory: /push/  
  - Device Profile: moon  
  
### Sample JSON  
```json
{
    "hostname": "GERTY",
    "lunartime": "2025-01-31T18:00:00-06:00",
    "location": "Lunar Industries",
    "iteration": 4,
    "oxygen": 88,
    "collectors": 4,
    "activecollectors": 3
}
```
### Sample Profile
```php
$JSONPROFILE['moon'] = array (
    'hostKey': 'hostname',
    'skipKey': array('lunartime', 'collectors'),
    'timeKey': 'lunartime',
    'keyPrefix': 'sam.';
)
```  
  
### Device Profiles  
Note: Since 'json.php' is distributed with the repository, it is recommended to create a separate file for custom profiles.  
If a file named 'jsonprofiles.php' exists in this directory, it is included automatically and by default.  
  
In the Sample Profile above:
`moon` (profile name) must be unique and is used to choose a profile via query string  
`hostname` is the key from the pushed JSON that contains the technical host name in Zabbix  
`lunartime`  and `collectors` are JSON keys to ignore (will not be sent to Zabbix)  
`lunartime` is the key from the pushed JSON that contains the time that the data was recorded  
`sam.` will be prefixed to each JSON key before sending it to Zabbix  
  
Note: If a device requires more complex processing, it is recommended to create a separate file (see "endec.php" as an example).  
  
### Zabbix Setup
1. Create a new host in Zabbix and set the "Host name" to match the value of the "hostKey" field from the JSON. In the example above, the hostname should be "GERTY".  
1. Create an item for each top-level entry in the JSON. In the example above, the keys should be:
    - sam.location
    - sam.iteration
    - sam.oxygen
    - sam.activecollectors

In this case, the key 'collectors' was not created bcause it's part of the 'skipKey' array and will not be sent to Zabbix.  
Each key is prefixed with 'sam.' because the 'keyPrefix' is set in the profile.  
The 'lunartime' from JSON will be used to set the timestamp (clock, ns) when sending the data to the Zabbix API.  
  
### Device Setup
1. Configure the device to send data to https://zabbix.example.com/push/json/?profile=moon  