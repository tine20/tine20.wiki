# ActiveSync

## ActiveSync Device Policies

It is possible to activate a security policy for the ActiveSync devices that synchronize with a Tine 2.0 server.

There is currently (2020-09-22) no GUI for creating/changing/assigning the policies - it has to be done in the database.

### Show Default Policy

```sql
mysql> select * from tine20_acsync_policy\G
*************************** 1. row ***************************
         id: 662e22c8a09c3f9b76008b46c8c70d3403689290
       name: Default Policy
description: Default Policy installed during setup
 policy_key: 4907295
json_policy: {"devicePasswordEnabled":"1","maxDevicePasswordFailedAttempts":"4","maxInactivityTimeDeviceLock":"180"}

```

### Create Custom Policy

You can adjust or add your own Policy Definitions to this table. The policies are saved as a JSON-encoded string.

### Supported Policies

see https://github.com/tine20/syncroton/blob/master/lib/Syncroton/Model/Policy.php

### Activate Policy for Devices

You need to set the ActiveSync config option "defaultPolicy" to assign a policy automatically to new devices (delete current devices to make them "new"):

```php
'ActiveSync' => [
  'defaultPolicy' => '662e22c8a09c3f9b76008b46c8c70d3403689290', // use the 'id' column from tine20_acsync_policy
],
```

### More Information

Detailed specs can be found in the Microsoft documentation: https://docs.microsoft.com/en-us/openspecs/exchange_server_protocols/ms-asprov/

Also see this issue with more questions and answers: howto setup or define active sync device policies #7200 (https://github.com/tine20/tine20/issues/7200)