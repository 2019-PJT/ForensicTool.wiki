### 1.   Fsstat dump.img

```
FILE SYSTEM INFORMATION
--------------------------------------------
File System Type: Ext4

…

InCompat Features: Filetype, Needs Recovery, Extents, 64bit, Flexible Block Groups,

…

METADATA INFORMATION
--------------------------------------------
Inode Range: 1 - 126977
Root Directory: 2
Free Inodes: 126965
Inode Size: 256

CONTENT INFORMATION
--------------------------------------------
Block Groups Per Flex Group: 16
Block Range: 0 - 507618
Block Size: 4096
Free Blocks: 489959

BLOCK GROUP INFORMATION
--------------------------------------------
Number of Block Groups: 16
Inodes per group: 7936
Blocks per group: 32768

Group: 0:
  Block Group Flags: [INODE_ZEROED, ]
  Inode Range: 1 - 7936
  Block Range: 0 - 32767
  Layout:
    Super Block: 0 - 0
    Group Descriptor Table: 1 - 1
    Group Descriptor Growth Blocks: 2 - 248
    Data bitmap: 249 - 249
    Inode bitmap: 265 - 265
    Inode Table: 281 - 776
    Uninit Data Bitmaps: 249 - 264
    Uninit Inode Bitmaps: 265 - 280
    Uninit Inode Table: 281 - 8216
    Data Blocks: 8217 - 32767
  Free Inodes: 7925 (99%)
  Free Blocks: 24545 (74%)
  Total Directories: 2
  Stored Checksum: 0x9027

```





**첫번째 Inode table의 블럭번호[0x08] = 0x0119 = 281**

```
inode가 256 bytes  -> 4K 블록당 16개의 inode가 존재 

블록 그룹 당 7936개의 아이노드 -> 7936/16=496개
Inode Table: 281 - 776 -> 776-280 : 496개

```



#### Inode bitmap

![image-20200701150317370](C:%5CUsers%5Cbykwo%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20200701150317370.png)

![image-20200701150334696](C:%5CUsers%5Cbykwo%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20200701150334696.png)

![image-20200701150350385](C:%5CUsers%5Cbykwo%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20200701150350385.png)

참고

 

[https://charsyam.wordpress.com/2018/12/15/%EC%9E%85-%EA%B0%9C%EB%B0%9C-ext4-%EC%97%90%EC%84%9C-%EB%8B%AC%EB%9D%BC%EC%A7%84-%EB%B6%80%EB%B6%84%EB%93%A4-1/](https://charsyam.wordpress.com/2018/12/15/입-개발-ext4-에서-달라진-부분들-1/)

위 주소에서 block group과 flexible block group의 차이를 잘 알 수 있다.

 

https://rrhh234cm.tistory.com/184

super block과 GDT의 그림

 

https://ext4.wiki.kernel.org/index.php/Ext4_Disk_Layout#Inode_Table

superblock과 GDT 비트

 

https://ext4.wiki.kernel.org/index.php/Ext4_Disk_Layout#Block_and_inode_Bitmaps

inode 비트들