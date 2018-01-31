## hakchi2 CE 1.0.0:
* Brand new fork by princess_daphie, DanTheMan827, and skogaby.
* Updated the core hakchi scripts to the latest
  * USB host / SD card support!
  * USB mode is auto-detected on boot -- if the console has no hub plugged in, you'll boot in device mode (to sync to internal NAND or SD)
  * NTFS is now fully supported
  * Separate game storage for multiboot users is now supported
  * Special characters in ROM names are now fully supported
  * Many more updates, please see KMFDManic's releases for hakchi1 notes. All hakchi1 features are present in hakchi2 CE (except for the ability to flash uboot.bin for SD users, hakchi1 is still required for this)
* Incorporated DanTheMan827's fixes for linked game export, etc.
* Incorporated numerous new UI additions from princess_daphie's fork of hakchi2
* Application will auto-update on start without needing a web installer (including the portable version)