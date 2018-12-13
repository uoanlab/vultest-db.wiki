## Synopsis
Software to install with a vulnerable environment

## Parameters
|Parameter|Necessary|type|Description|
|:-------:|:-------:|:-----:|:----------|
|name|yes||Name of software.|
|os_depend|yes| ・true <br> ・false|If you want to install software by source code, os_depend is false.　If os_depend is true, you use package tool(apt, yum).|
|version|no||Version of software.<br> If os_depend is false, version is Necessary.|
|configure_command|no||set configure command.|
|src_dir|no||Path to install source code of software. If you do not decide path, src_dir is false. <br> If os_depend is false, src_dir is Necessary.|

## Available software