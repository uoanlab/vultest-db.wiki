# Overview
A configuration of vulnerable environment is described in a 
[YAML](https://en.wikipedia.org/wiki/YAML) file.


# Example: CVE-2015-3224
![configuration file CVE-2015-3224](https://user-images.githubusercontent.com/19908215/59012230-ef5c5b00-8871-11e9-81d6-832becd9b382.png)



***

# Modules
*  [[cve|Common Module: cve]]
*  [[attack_vector|Environment Module: attack_vector]]
*  [[reload|Environment Module: reload]]
*  [[construction|Environment Module: construction]]


|Parameter|Essential|Value|Description|
|:-------:|:-------:|:--:|:--------|
|cve|yes|CVE ID|The vulnerability, as CVE ID, to be configured and tested.|
|attack_vector|yes|local or remote|How the vulnerability may be exploited.|
|reload|yes|boolean|After the construction, restart of the vulnerable environment is required or not.|
|construction|yes|see below|Base OS, vulnerable software, and related components.|


## "construction" module
This module has nested components.


### Parameter: os
Configuration of the base OS.

### Sub-parameters
|Parameter|Essential|Value|Description|
|:-------:|:-------:|:---|:-------------|
|name|yes|string|Name of the OS.|
|version|yes|string|Version of the OS.|
|vulnerability|no|boolean|If the target vulnerability exists in the OS, this value is `true`.|
|default_method|no|{apt, yum, gem, source}|The default installation method of software packages.|

### Available operating systems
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


### Examples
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


### Parameter: user
User name to be used.

### Sub-parameters
|Parameter|Essential|Value|Description   |
|:-------:|:-------:|:---|:-------------|
|name|no|string|User name.|


### Example
~~~
user:
    - rails
    - gouser
~~~


## Parameter: vul_software
Vulnerable software to be installed and tested.

### Sub-parameters
|Parameter|Essential|value|Description|
|:-------:|:-------:|:--:|:----------|
|name|yes|string|Name of the software.|
|version|yes|string|Version of the software.|
|method|no|{apt, yum, gem, source}|Installation method. If it is not specified, "os/default_method" is used.|
|user|no|string|User name for using vulnerable software.|
|configure_command|no|string|Command to be used for configuration.|
|src_dir|no|string|Path to install the software from source. If "method" is "source", this parameter is necessary.|

### Restrictions
* The "apt" and "yum" methods can NOT be used for shell and kernel packages.
* The "source" method is used for some packages in the ready-to-use configurations: apache-httpd, orientdb, and ruby.


### Examples
~~~
vul_software:
    name: rails
    user: rails
    version: 4.2.6
    method: gem
~~~


### Parameter: related_software
Related software packages to be installed.
In addition to the sub-parameters, the same ones of "vul_software",
the following sub-parameter is available.


***

## Tailored configuration
Setting a [[special configuration|special configuration]] to vulnerable environment.


### Parameter: content
|Parameter|Essential|Value|Description|
|:-------:|:-------:|:--:|:--------|
|content|yes|string|Path to the special configuration.|

#### Examples
~~~
content: content/CVE-2015-3224/rails
~~~ 


## Parameter: prepare
Specific commands to be executed.

### Sub-parameters
|Parameter|Essential|Value|Description|
|:-------:|:-------:|:--:|:----------|
|msg|yes|string|A sequence of execution commands.|

### Example, as an example of OrientDB to start up
~~~
prepare:
  msg:
     - 'sudo su -'
     - 'cd /usr/local/src/orientdb-community-2.2.20/bin'
     - './server.sh'
~~~ 


***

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

