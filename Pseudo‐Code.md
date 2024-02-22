Set virtual machine name

Set virtual machine base image

Set virtual machine directory path

Set logs file name

Set logs directory path

Set number of snapshots to retain

Determine number of previous snapshots and their names

Determine current snapshot name

Determine virtual machine state

If virtual machine is dead
* Start virtual machine

Disable apparmor

Create snapshot with current name in virtual machine path directory

Determine if a blockcommit needs to occur based on the number of snapshots and the number of snapshots to retain

If blockcommit needs to occur
* Blockcommit oldest snapshot into base image

If virtual machine was dead
* Shutdown virtual machine

If virtual machine was running
* Enable apparmor

Write log file to log directory path