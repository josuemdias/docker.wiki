  1 - adionar novo disco
   2 - lsblk             - para visualizar as partições
   3 - fdisk /dev/sdxxx  - para particionar o disco 
          opções - n , p  defauf  -> w 
   4 - mkfs.ext4 /dev/sdx1     - para criar o sistema de arquivo
   5 - mkdr /disk1       - para criar diretorio para montantagem 
   6 - blkid /dev/sdx1   - para visualizar e copiar o id   UUID=77875656-45456456456-45644-45464654564
   7 - nano /etc/fstab    -  para adionar o uuid e  ponto de montagem, o sistema de arquivo defauls
   8 - mount -a - para montar 
  }