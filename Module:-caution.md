## Synopsis
Setting a user executes processing by the hand. 

## Parameters
|Parameter|Necessary|type|Description|
|:-------:|:-------:|:--:|:----------|
|type|yes|setup<br>start-up|`setup`: Setting vulnerable environment by the hand <br> `start-up`: Start up software by the hand with vulnerable environment|
|msg|yes||Cotent of processing|

## Example
~~~
# Specify the number of CPU
caution:
  - type: setup
    msg: 
      - at least two CPU cores.

# Startup OrientDB
caution:
  - type: start-up
    msg:
      - 'sudo su -'
      - 'cd /usr/local/src/orientdb-community-2.2.20/bin'
      - './server.sh'
~~~ 
