Welcome to the zabbix-playground wiki!

All this changes and fixes are for Zabbix4.2 on Ubuntu 16.04 LTS
May or may not work on another Zabbix Version / OS Version 
Fixes:

discovery rule "AWSS3.**********.com:aws.s3.bucket.discovery" became not supported: Invalid discovery rule value: cannot parse as a valid JSON object: invalid object format, expected opening character '{' or '[' at: '**Unable to locate credentials. You can configure credentials by running "aws configure**".'


This is happening because your zabbix user dont have permission to run aws command, chown aws to zabbix:zabbix