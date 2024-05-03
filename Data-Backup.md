It is each researcher's responsibility to ensure that critical data is always protected and backed up. An approved data backup system is one which is automatic (no user intervention required) and copies the data off the originating computer to a separate computer or storage device (preferably geographically separate). RAID and similar technology is not a backup.  It is very important to also periodically test the ability to restore files from the backup system that you are using.  ICL IT provides the following recommendations.

## ICL office computers
If you use an ICL provided laptop or desktop computer, it must be configured with an approved and tested data backup service.  You may use an Apple Time Capsule or the [ICL Time Machine](Time_Machine) [ICL Time Machine](ICL_Time_Machine) backup service if you are regularly connected to the UTK network. For Windows and Linux computers, please contact iclhelp@icl.utk.edu. We also recommend that disk encryption is turned on for any laptops.

## ICL home directories
Global home directories on ICL research infrastructure systems is backed up nightly.  This includes NFS-mounted /home/ on the Saturn and Phi clusters as well as other systems if they use an NFS-mounted /home/.  On some older systems, /home/ is a local filesystem, and this area is not backed up.  It is your responsibility to make sure that critical data is only stored on backed-up filesystems.  Older systems with local /home/ will be gradually phased out or converted to use NFS /home/ areas.

## ICL web sites
All data that resides on the main ICL web server is backed up nightly.

## Other ICL storage
Any other storage areas such as /tmp/ on research computers should not be assumed to be backed up.  These areas are for temporary data storage only.