В Linux устройства обозначаются файлами. Например, диски обозначаются как `/dev/sdx`, где вместо `x` может быть `a`, `b`, `c` и т.д. по кол-ву подключенных дисков. Разделы дисков обозначаются как `/dev/sdxn`, где вместо `n` может быть цифра `1`, `2` и т.д. Если таких разделов нет, значит диск не размечен.

Создать разделы для диска можно с помощью программы `fdisk`.
```
$ sudo fdisk /dev/sda
```

`p` - просмотреть существующие разделы

`n` - создать новый раздел

`w` - нужно ввести по окончании ввода всех параметров, при создании раздела, чтобы применить эти изменения

Создать файловую систему на разделе жёсткого диска, нужно:
```
$ sudo mkfs.ext4 /dev/sda1
```

Монтировать файловую систему:
```
$ sudo mount /dev/sda1 /mydata
```

Сменить владельца директории рекурсивно (чтобы записывать туда файлы без `sudo`):
```
sudo chown -R $USER /mydata
```

Более подробно это описано в книге Д. Колисниченко - "Командная строка Linux", в главах 4 и 9.

Также, закреплённая файловая система (с помощью mount) может слетать после перезагрузки. Ссылки, чтобы понять и разобраться с этой проблемой: [раз](https://wiki.archlinux.org/title/Fstab), [два](https://askubuntu.com/questions/45607/how-to-mount-partition-permanently)

# Change size of swapfile
https://askubuntu.com/a/1177939/446281

#### Resize Swap to 8GB
```
# Turn swap off
# This moves stuff in swap to the main memory and might take several minutes
sudo swapoff -a

# Create an empty swapfile
# Note that "1G" is basically just the unit and count is an integer.
# Together, they define the size. In this case 8GB.
sudo dd if=/dev/zero of=/swapfile bs=1G count=8

# Set the correct permissions
sudo chmod 0600 /swapfile

sudo mkswap /swapfile  # Set up a Linux swap area
sudo swapon /swapfile  # Turn the swap on
```

#### Check if it worked
```
grep Swap /proc/meminfo
```
#### Make it permanent (persist on restarts)
Add this line to the end of your /etc/fstab:
```
/swapfile swap swap sw 0 0
```