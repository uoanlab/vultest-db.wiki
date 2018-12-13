## Synopsis
Setting for information to be added to a vulnerable environmental report.<br>
It is not information which NVD database does not have.

## Parameters
|Parameter|Necessary|type|Description|
|:-------:|:-------:|:--:|:----------|
|msg|yes||Adding Infomation to a vulnerable environmental report|

## Example
~~~
# Case CVE-2014-6271
report:
  msg:
    - Exist cgi file
    - Permission of cgi file is 755

# Case CVE-2017-7308
report:
  msg:
    - at least two CPU cores.
~~~