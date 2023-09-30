In this lab, I was tasked with creating a modifiable desktop for 3 users on the network and being able to edit how they interact with their desktop workstations. For example. I removed the recycle bin from the user's desktops so they can no longer abuse it. I also turned off "show last login" on the workstation to increase security measures.

In preparing for the upcoming assessment on 10-3, I've been reviewing the previous labs and tech journal entries I have. I'm confident I can get everything done and set up within the 24-hour window. Here is the diagram of the network below. I am unsure if this is correct but this is what I developed.

+------------------------+       +----------------------+       +-----------------------+
|                        |       |                      |       |                       |
|    Windows 10 Server   |-------|    Windows 10       |-------|        CentOS         |
|                        |       |     Workstation     |       |                       |
+------------------------+       +----------------------+       +-----------------------+
                                        |
                                        |
                                +------------------+
                                |                  |
                                |     Firewall     |
                                |                  |
                                +------------------+
                                        |
                                        |
                                +------------------+
                                |                  |
                                |   matthew.local   |
                                |                  |
                                +------------------+
