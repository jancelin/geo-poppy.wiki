Une chose magique avec le raspberry, c'est que vous pouvez changer de machine avec la même carte sd et ça marche. Vous pouvez également copier votre carte et réinstaller l'image sur une autre carte, ça marchera également.

1. Procédure de sauvegarde :

* Mettre la carte sd dans un pc, faire un ''' df -h ''' pour l'identifier puis :

'''
sudo dd if=/dev/mmcblk0 | gzip -9 > ./sauv_rpi.img.gz
'''

2. Remonté de sauvegarde vers une autre carte :

'''
gunzip ./sauv_rpi.img.gz
df -h
umount /dev/mmcblk0p1
umount /dev/mmcblk0p2

sudo dd bs=4M if=./sauv_rpi.img of=/dev/mmcblk0
'''
