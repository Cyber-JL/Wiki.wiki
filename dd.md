dd - copies blocks from input and output can be a file, disk, or partition/volume (bit by bit copy)
  * `sudo dd if=/dev/sdb1 of=image4.dd
  * ` bs=1M`(bs = block size)
  * `conv=noerrpr` (conv=noerror - if bad sector is found skip and keep copying)
  * `
