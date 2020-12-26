## Network Configuration

## Storage Configuration
https://www.truenas.com/docs/hub/initial-setup/storage/

**Keypoints**
- Make sure that the disks are all the same size otherwise you wouldn't get the maximum capacity out of each disk. Sometime it is better to just create separate vdisk if the sizes are not all them same to maximize capacity.
- Make sure there's a between redundancy and storage space. There should be at least a one drive fault tolerance for every 5 drives. 
- You can add SSD's as cache drives in order to speed up read and write time.