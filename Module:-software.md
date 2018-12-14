## Synopsis
Software to install with a vulnerable environment

## Parameters
|Parameter|Necessary|type|Description|
|:-------:|:-------:|:--:|:----------|
|name|yes||Name of software.|
|os_depend|yes|true false|If you want to install software by source code, `os_depend` is false. If `os_depend` is true, you use package tool(apt, yum).|
|version|no||Version of software.<br> If `os_depend` is false, version is Necessary.|
|configure_command|no||set configure command.|
|src_dir|no||Path to install source code of the software. If you do not decide path, `src_dir` is false. <br> If `os_depend` is false, `src_dir` is Necessary.|

## Available software
|Name of software|
|:---------------|
|All apt pachage|
|All yum pachage|
|apache-httpd|
|orientdb|
|ruby|
|rails|

If you do not find software which you want to use, I hope that you send issue. I can increase the variety of software.

## Example
~~~
# Update kernel to 4.4.0-21-generic and install libfuse-dev and pkg-config
software:
  - name: linux-image
    version: 4.4.0-21-generic
    os_depend: true
    affect_kernel: true
  - name: libfuse-dev
    os_depend: true
  - name: pkg-config
    os_depend: true

# Install unzip, java-1.8.0 and orientdb
software:
  - name: unzip
    os_depend: true
  - name: java-1.8.0-openjdk.x86_64
    os_depend: true
  - name: orientdb
    version: 2.2.20
    os_depend: false
    src_dir: /usr/loacl/src
~~~
