## Synopsis
Configuration of OS

## Parameters
|Parameter|Necessary|type|Description   |
|:-------:|:-------:|:---|:-------------|
|name|true||Name of OS|
|version|true||Version of OS|

## Available OS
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

## Example
~~~
# Case OS is CentOS 6.5
os:
    name: centos
    version: 6.5

# Case OS is Ubuntu-16.04.1
os:
    name: ubuntu
    version: 16.04.1
~~~ 