# Using sshfs to edit code sitting on a Lushroom Pi

## sshfs

Developing software that runs on a Raspberry Pi can be challenging. You need the code to run on an ARM architecture and it needs to access the HDMI/TCP/whatever ports on the 'Pi itself but, ideally, you don't want to _edit_ the code on the Pi, especially if you've turned off the desktop GUI system and the 'Pi is headless. Unfortunately, this is the case on a Lushroom Pi.  

Thankfully, there are a few tools that help us to smooth down our development workflow so that we can edit code running on the Pi in our favourite code editors of choice.

Enter from stage left, `sshfs`

[sshfs](https://github.com/libfuse/sshfs) is a utility that mounts remote filesystems. In this context, the remote filesystem we want to mount is on the Lushroom Pi. I'd recommend installing it. It's included in most full-fat Linux distributions, Google is your friend for MacOS, *Windows instructions pending*.

For example, say you want to make a modification to the code in the `lrpi_player` repository. Whilst ssh'd in to the 'Pi like:

```
ssh -i $PATH_TO_SSH_KEY lush@$LRPI_IP
```

You may have cloned the `lrpi_player` repository in to `/home/lush/lrpi_player` like:

```
lrpi-shell-01 $ git clone git@github.com:LUSHDigital/lrpi_player.git 
```

You can happily edit the code via `ssh` in some command line editor like nano / emacs/ vi / something else and everything would be fine. But it would be _nicer_ if we could use the Python development toolchain we already have on our system.

Back on your development laptop/workstation, mount the `lrpi_player` repo on the 'Pi to a folder on your local machine:

```
sudo sshfs -o allow_other,defer_permissions,IdentityFile=$PATH_TO_SSH_KEY lush@$LRPI_IP:/home/lush/lrpi_player ./mnt
```

This will mount the `lrpi_player` directory on the 'Pi to a directory called `./mnt` on your development machine. You can now edit, save and push the code on the Pi's filesystem using the tools you're used it. Yet another reason to put off learning Vi.

## sshfs: a warning

*NOTA MOLTO, MOLTO BENE*: `sshfs` does mounting magic over the network. If your network connection is interrupted while the network mount is active, odd things may happen, especially if you're in the middle of, for example, pushing code to a remote repository.

It's good practice to unmount the sshfs directory when you're done like:

```
sudo umount ./mnt
```

(yes, I did mean to type `umount`, NOT unmount)