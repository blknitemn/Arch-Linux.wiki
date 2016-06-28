To install drivers, and extras for virtualbox as a client

sudo pacman -S virtualbox-guest-iso

If recieve a "==> No kernel 4.1.20-1-lts headers. You must install them to use DKMS!"

dkms -q install -m vboxhost -v 5.0.16_OSE -k 4.6.3-1-ARCH