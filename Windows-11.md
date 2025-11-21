Welcome to the homelab wiki!

Sound pass through:
Use 
```
    <sound model='ich9'>
      <audio id='1'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x1b' function='0x0'/>
    </sound>
    <audio id='1' type='pulseaudio'/>
    <video>

```

This will actually connect to pipewire by default in Ubuntu 25.04

. PipeWire / pipewire-pulse: ensure they always run for your user

On Ubuntu 25.04, PipeWire and pipewire-pulse are user services. They already run as whoever is logged in (UID 1000 etc), not as root.
[4](https://askubuntu.com/questions/1511764/what-is-the-default-audio-setting-with-lubuntu-24-04-and-how-do-i-modify-it#:~:text=Ubuntu%20uses,to%20manage)
[3](https://askubuntu.com/questions/1432040/what-is-the-relation-between-pipewire-and-pulseaudio-on-ubuntu-22-04#:~:text=PipeWire%20is,enabled%20and)

To make sure they are always started for your user when you log in:
Bash

systemctl --user enable --now pipewire.service pipewire-pulse.service

Check:
Bash

systemctl --user status pipewire.service pipewire-pulse.service
pactl info

pactl info should show a Pulse server string under /run/user/$(id -u)/pulse/native and a name like “PulseAudio (on PipeWire …)”.
[5](https://askubuntu.com/questions/1406646/ubuntu-22-04-audio-output-not-working-dummy-audio#:~:text=26%20Pipewire,don%27t%20work%3F)
[7](https://askubuntu.com/questions/1525336/why-do-i-hear-crackling-sounds-on-ubuntu-24-04-how-can-i-fix-it#:~:text=33%20The,namely%20pipewire-pulse.)

You generally do not want to run these as root or as some other user.
2. Make libvirt/QEMU VMs run as your user (fixes audio perms)

The permission problem is:

    PipeWire / pipewire-pulse sockets live under /run/user/yourUID/….
    Libvirt usually runs QEMU as libvirt-qemu (different UID), which can’t reach those sockets by default.
    [2](https://forum.level1techs.com/t/debian-libvirt-qemu-pulseaudio-user-permissions/223751#:~:text=I%27m%20struggling,at%20/run/user/1000/pulse/native/.)
    [1](https://www.reddit.com/r/VFIO/comments/10abkz8/trying_to_switch_to_audio_typepulseaudio_no/#:~:text=If%20qemu,being%20traversable)

You can force VMs to run as your desktop user:

    Edit libvirt’s QEMU config with vim (as root):

sudo vim /etc/libvirt/qemu.conf


user = "mbeisser"
group = "hosted"

This is the standard way to make libvirt use a non-default user.
[6](https://wiki.archlinux.org/title/Libvirt#:~:text=VM%20autostart,bridges%20or)

    Restart libvirt:

Bash

sudo systemctl restart libvirtd

    Now VM processes will run as your user, so they can connect to /run/user/yourUID/pulse/native (i.e. PipeWire’s Pulse shim). That fixes the “permissions” issue when you set VM audio to type='pulseaudio'.
    [2](https://forum.level1techs.com/t/debian-libvirt-qemu-pulseaudio-user-permissions/223751#:~:text=I%27m%20struggling,at%20/run/user/1000/pulse/native/.)
    [1](https://www.reddit.com/r/VFIO/comments/10abkz8/trying_to_switch_to_audio_typepulseaudio_no/#:~:text=If%20qemu,being%20traversable)

    In the VM XML (using vim):

Bash

EDITOR=vim virsh edit your-vm-name

Use:
Plaintext

<audio id='1' type='pulseaudio'/>
<sound model='ich9'>
  <audio id='1'/>
  <address type='pci' domain='0x0000' bus='0x00' slot='0x1b' function='0x0'/>
</sound>

That makes QEMU talk to Pulse, which on Ubuntu 25.04 is actually pipewire-pulse under the hood.
[4](https://askubuntu.com/questions/1511764/what-is-the-default-audio-setting-with-lubuntu-24-04-and-how-do-i-modify-it#:~:text=Ubuntu%20uses,to%20manage)
[3](https://askubuntu.com/questions/1432040/what-is-the-relation-between-pipewire-and-pulseaudio-on-ubuntu-22-04#:~:text=PipeWire%20is,enabled%20and)

With this setup:

    PipeWire + pipewire-pulse always run as your user.
    VMs also run as your user.
    Audio from the Windows VM goes through type='pulseaudio' → PipeWire → your motherboard speakers.