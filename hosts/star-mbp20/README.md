# its a 2020 macbook pro

https://wiki.t2linux.org/guides/preinstall/

I had to make the partition in macos, and also use the shell script to copy the firmware files to the EFI partition

https://wiki.t2linux.org/tools/firmware.sh

https://wiki.t2linux.org/distributions/nixos/installation/

then enable booting from usb, then create the nix install

I used ethernet

now to rebuild the flake i do this 

```
sudo nixos-rebuild switch --flake /home/star/config/hosts/star-mbp20/ --impure
```



```
sudo nix-env --list-generations --profile /nix/var/nix/profiles/system

nix-collect-garbage -d
sudo nix-collect-garbage -d
```

need to rebuild after clearing old generations so it updates grub
