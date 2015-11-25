Welcome to the aws-hadoop wiki!

**What is required for the project to run locally?**

_The install instructions are documented in the readme.md, please see them._

**What python libraries does this project uses?**

_fabric_

_Fabric is used to run remote shell command or local commands very easily. Various operations in this project have been encapsulated as fabric tasks and provision_hadoop_cluster task runs all the required tasks._

**What is salt and why it is used in the project?**

_Salt is used for configuration managememt (just like puppet and chef). From a single machine (referred a salt master), we can run shell commands on the target hosts (referred as minions)._

_Salt uses zeromq protocol and it is quite faster than the ssh used by fabric. So, we tried to use salt wherever we can. It also supports parallelism by default._

_Eg: salt master process runs on a node called "saltmaster" and salt minion processes run on all hadoop nodes. Running this command on saltmaster will apply the updates on the minions (hadoop nodes)_

_salt "*" cmd.run "sudo apt-get update"_

_The alternative would be use login to each hadoop node using ssh and run the shell command, "sudo apt-get update"_