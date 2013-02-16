This page will document all security concerns related to Archipel. It's a must-read if Archipel is going to be used by more people than just you.

## "define" permission on the virtual machine

Untrusted user should not be given the "define" permission. It allows user to edit the XML descriptor of the virtual machine where they can set **all** they want. In worst case, local disk on host (e.g. /dev/sda) can be mounted read-only to virtual machine and all the data can be read.

"xmldesc" permission is about reading the virtual machine XML descriptor. That is, user won't be able to access the "Definition" tab if not given an "xmldesc" permission.

* "define" and "xmldesc" - user is able to define the virtual machine as they want
* "xmldesc" only - user can access the Definition tab in read-only mode
* "define" only - user can't access the Definition tab, as they can't access the XML

There is also `enable_block_device_access` setting in /etc/archipel/archipel.conf but it doesn't do anything useful while the user can edit the XML directly. 
