### インストール方法
https://www.raspberrypi.org/help/noobs-setup/

### SDカードをフォーマットする
使ったアプリはこれ[SD Formatter for Mac](https://www.sdcard.org/downloads/formatter_4/eula_mac/index.html)  

SDカード挿して内容確認
```
reyamagu$ diskutil list
/dev/disk2
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *30.9 GB    disk2
   1:             Windows_FAT_32 NO NAME                 30.9 GB    disk2s1
```

なんか変わってない気がする・・・
```
reyamagu$ diskutil list
/dev/disk2
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *30.9 GB    disk2
   1:             Windows_FAT_32 RASP                    30.9 GB    disk2s1
```