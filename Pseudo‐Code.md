Set virtual machine name and base image

Set virtual machine directory path

Set logs directory path

Set number of snapshots to retain

Determine current snapshot name

Determine new snapshot name

Determine number of existing snapshots and their names

Determine virtual machine state

Function to disable app armor

Function to create snapshot with current name in virtual machine path directory

Determine if a blockcommit needs to occur based on the number of snapshots and the number of snapshots to retain

Function to blockcommit snapshot to the base image

Function to enable apparmor

If virtual machine running
* call disable apparmor function
* call create snapshot function
* call blockcommit snapshot function
* call enable apparmor function

If virtual machine dead
* start virtual machine
* call disable apparmor function
* call blockcommit snapshot function
* blockcommit oldes snapshot
* shutdown virtual machine

Write log file to log directory path