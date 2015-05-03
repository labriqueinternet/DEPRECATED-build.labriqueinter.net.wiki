Welcome to the build.labriqueinter.net wiki!

# Prepare an image for upload (torrent/http)

* Compress the image
```shell
img=labriqueinternet_"$(date '+%d-%m-%Y')".img
loop=$(sudo losetup -f) 
sudo losetup -o 1048576 $loop $img
sudo mount $loop /mnt
sudo sfill -z -l -l -f /mnt
sudo umount /mnt
tar cfJ $img.tar.xz $img
```

* Create the meta file (torrent)
```shell
img=labriqueinternet_"$(date '+%d-%m-%Y')".
btmakemetafile http://ldn-fai.net:6969/announce labriqueinternet_"$(date '+%d-%m-%Y')".tar.xz --announce_list 'http://ldn-fai.net:6969/announce|http://torrent.gresille.org/announce' --comment 'La Brique Internet : http://labriqueinter.net/' --httpseeds 'http://repo.labriqueinter.net'
```

* Upload the `tar.xz` and `torrent` files on `mirabelle` (for http://repo.labriqueinter.net/)

* Upload the `torrent` file on `ginkgo` in `/torrent/btfiles/` (for allowed torrent on LDN tracker)