# Environment Module: construction
## Synopsis
Configuration of a vulnerable enviornment

## Parameters
## Parameter : os
### Synopsis
Configuration of OS
### Parameters
|Parameter|Necessary|type|Description   |
|:-------:|:-------:|:---|:-------------|
|name|yes||Name of OS.|
|version|yes||Version of OS.|
|vulnerability|no|true<br>false|If OS includes a vulnerability `true`.|
|default_method|no|apt<br>yum<br>gem<br>source|Setting alias for install method.|

### Available for Use OS
|OS name|OS version|
|:-----:|:--------:|
|ubuntu|14.04.0|
|ubuntu|14.04.1|
|ubuntu|14.04.2|
|ubuntu|14.04.3|
|ubuntu|14.04.4|
|ubuntu|16.04.1|
|ubuntu|16.04.2|
|ubuntu|16.04.3|
|ubuntu|16.04.4|
|centos|6.5|
|centos|6.8|
### Example 
~~~
os:
    name: centos
    version: 6.8

os:
    name: ubuntu
    version: 14.04.1
    vulnerability: yes
    default_method: apt
~~~

## Parameter: user
### Synopsis
Configuration of users for using system
### Parameters
|Parameter|Necessary|type|Description   |
|:-------:|:-------:|:---|:-------------|
|name|no||User name.|
### Example
~~~
user:
    - rails
    - gouser
~~~

## Parameter: vul_software
### Synopsis
Vulnerable software to install with a vulnerable environment
### Parameters: Detail of vul_software
|Parameter|Necessary|type|Description|
|:-------:|:-------:|:--:|:----------|
|name|yes||Name of software.|
|version|yes||Version of software.|
|method|no|apt<br>yum<br>gem<br>source<br>|Installation method.<br> If `method` is false, `method` is `default_method`.|
|user|no||User name for using vulnerable software.|
|configure_command|no||Set configure command.|
|src_dir|no||Path to install source code of the software. If `method` is `source`, `src_dir` is Necessary.|
### Available for Use Software
#### apt 
All softwares other than shell and kernel.
#### yum
All softwares other than shell and kernel.
#### gem
All softwares
#### source
* apache-httpd
* orientdb
* ruby <br>

If you do not find software which you want to use, I hope that you send issue. I can increase the variety of software.

### Example
~~~
vul_software:
    name: rails
    user: rails
    version: 4.2.6
    method: gem
~~~

## Parameter: related_software
### Synopsis
Related software to install with a vulnerable environment<br>
How to use in the same Parameter: vul_software
## Parameter
### Synopsis
Setting a [[special configuration|special configuration]] to vulnerable environment.
### Parameters: content
|Parameter|Necessary|type|Description|
|:-------:|:-------:|:--:|:--------|
|content|yes||Path of special configuration.|
### Example
~~~
#Case CVE-2015-3224
content: content/CVE-2015-3224/rails
~~~ 

## Parameter: prepare
### Synopsis
Setting a user executes processing by the hand. 
### Parameters
|Parameter|Necessary|type|Description|
|:-------:|:-------:|:--:|:----------|
|msg|yes||Cotent of processing|
### Example
~~~
# Startup OrientDB
prepare:
  msg:
     - 'sudo su -'
     - 'cd /usr/local/src/orientdb-community-2.2.20/bin'
     - './server.sh'
~~~ 

## Example
~~~
# reference
# https://www.exploit-db.com/exploits/44068

cve: CVE-2017-11467
attack_vector: remote

construction:
  os:
    name: centos
    version: 6.8
    default_method: source
  vul_software:
    name: orientdb
    version: 2.2.20
    src_dir: /usr/loacl/src
  related_software:
    - name: unzip
      version: 6.0-5.el6
      method: yum
    - name: java
      version: 1.8.0-openjdk.x86_64
      method: yum
  prepare:
    msg:
      - 'sudo su -'
      - 'cd /usr/local/src/orientdb-community-2.2.20/bin'
      - './server.sh'
~~~