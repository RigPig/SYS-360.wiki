![image](https://github.com/user-attachments/assets/04cd9ff3-027e-4666-a654-69f281bade11)

- I created a storage volume and attached it to an EC2 instance, but it doesn't show in my filesystem.

- Remember, you have to mount it to the disk.


![{B2D1BC27-AEA5-4DF7-BE00-CBB91A4636ED}](https://github.com/user-attachments/assets/72abfc54-0df3-4103-8a59-8639d1493286)

![image](https://github.com/user-attachments/assets/f121f148-59ec-4ba3-9068-3870ad73ad88)

- Here, I made a file system in device name I specified in the volume setup. I made a directory and mounted the file system to the directory. I can now use the storage volume.

## Snapshots

- The same way I snapshot entire instances, like the VMs I use, you can snapshot individual storage instances with AWS

- You just need to remount the snapshotted EBS store whenever you want to attach it to a device.





