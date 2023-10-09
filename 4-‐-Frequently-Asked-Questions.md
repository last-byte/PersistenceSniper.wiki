This section provides answers to the Frequently Asked Questions regarding Persistence Sniper.

1. Can this tool be used without admin rights?
No, as most of the checks performed by it require admin rights.

2. Doesn't that force you to leave privileged credentials on the remote machines it's run on?
No, only on the machine the admin is working from, thanks to how PowerShell Remoting works.

3. Can PersistenceSniper be run on disk images and not live systems?
No, as of now PersistenceSniper only works on powered up hosts. Building a version that performs checks on forensic images is something I'm thinking about, but it will probably require a new tool. I'm looking into it though.