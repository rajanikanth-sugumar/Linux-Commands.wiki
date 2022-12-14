# Linux-Commands - QRG

**mv - Move (or rename) files / move directory**

* -i, --interactive prompt before overwriting
* -f, --force do not prompt before overwriting
* -n, --no-clobber do not overwrite an existing file

**cp - Copy files and directories**

* -s, --symbolic-link make symbolic links instead of copying
* -l, --link hard link files instead of copying
* -R, -r, --recursive copy directories recursively
* -i, --interactive prompt before overwriting (overrides a previous -n option)

**rm - Remove files or directories**

* -f, --force ignore nonexistent files, never prompt
* -r, -R, --recursive remove directories and their contents recursively
* -i    prompt before every removal
* -I     prompt once before removing more than three files, or when removing recursively. Less intrusive than -i, while still giving protection against most mistakes.

cat - Concatenate files and print on the standard output

* -n, --number number all output lines
* -s, --squeeze-blank suppress repeated empty output lines

**Print the first 10 lines of each FILE to standard output.**
* head – output the first part of files

**Print the last 10 lines of each FILE to standard output.**
* tail – output the last part of files


## Find Command
* find /home/linuxize -type f -name document.pdf
* find /var/log/nginx -type f -name '*.log.gz'
* find /etc/dovecot/conf.d -name "*.conf" -mtime 5
* find /var/log/ -name `*. temp` -delete
* find /home/linuxize -type f -iname document.pdf (case-insensitive search with -iname)

### For instance, to find all directories in the current working directory, you would use:

* find . -type d

The common example would be to recursively change the website file permissions to 644 and directory permissions to 755 using the chmod command:

* find /var/www/my_website -type d -exec chmod 0755 {} \;
* find /var/www/my_website -type f -exec chmod 0644 {} \;

### To Find and Move or Delete:
* find -name "*.txt" -type f -print0 | xargs -0 mv -t ~/Downloads/text_directory/

  **Simple `find|xargs` approach**
  Find files named core in or below the directory /tmp and delete them.

*   **$ find /tmp -name core -type f -print | xargs /bin/rm -f**

  Note that this will work incorrectly if there are any filenames containing newlines, single or double quotes, or spaces.
  
  **Safer `find -print0 | xargs -0` approach**
Find files named core in or below the directory /tmp and delete them, processing filenames in such a way that file or directory names   containing single or double  quotes,  spaces  or newlines are correctly handled.

*    **$find /tmp -name core -type f -print0 | xargs -0 /bin/rm -f**


The -name test comes before the -type test  in order to avoid having to call stat(2) on every file.



## Process

* ps -e | grep chromium
* ps -ef | grep $USER
* ps aux | grep artha

## Linux Admin Commands

* useradd/adduser
* deluser/userdel
* passwd – change user password

##  UFW
* sudo ufw status numbered verbose
* sudo ufw status numbered
* sudo ufw insert 1 deny from 182.254.0.0/16 to any
* sudo ufw insert 1 deny from 182.254.0.0/16 to any
* sudo ufw insert 1 deny from 123.58.0.0/16 to any
* sudo ufw deny from 15.15.15.51
* sudo ufw delete 3
* sudo ufw allow ssh
* sudo ufw insert 13 allow 'Nginx HTTP'
* systemctl status nginx


## Wget
* wget -O [file_name] [URL]
* wget -mk -w 20 http://www.example.com/

* -m turn on mirroring
* -k make links suitable for local browsing
* -w wait 20 seconds between each download. This is to avoid placing extra strain on the remote server.

**wget -b http://archlinux.mirrors.uk2.net/iso/2016.09.03/archlinux-2016.09.03-dual.iso**

## cURL

**Verify Short URLs**
* curl -sIL http://****.ly/1dadaw | grep ^Location;
* curl -sIL https://bit.ly/o45vsv | grep -i ^location;

**Weather**
* curl http://wttr.in/LOCATION**
* curl https://v2.wttr.in/LOCATION**

**Find external IP info**
* curl ipinfo.io
* curl -s https://4.ifcfg.me
* curl -s http://whatismyip.akamai.com
* curl ifconfig.me
* curl -s icanhazip.com
* curl ipinfo.io/2x7.4x.x3.x1
* curl ifconfig.me/2xy.x6.x3.4x

**Download File**
* curl -O -C - https://www.&&&&&.pdf
* curl -o pic-of-the-day.jpg https://apod.nasa.gov/apod/image/1912/Orava_Duskova_WinterHexagon.jpg
* curl -O https://apod.nasa.gov/apod/image/1912/Orava_Duskova_WinterHexagon.jpg
* curl --remote-name https://apod.nasa.gov/apod/image/1912/Orava_Duskova_WinterHexagon.jpg

**Download Multiple Files**
* curl -O file1.txt -O file2.pdf -O file3.zip
* curl -O https://apod.nasa.gov/apod/image/1912/Orava_Duskova_WinterHexagon.jpg \
-O https://persiadigest.com/uploads/gallery/1547451742.jpg \
-O https://persiadigest.com/uploads/gallery/1547452172.jpg

**Download Files using Parts of URLs**
curl -O https://pictures.com/uploads/gallery/10[1-10:1].jpg
_This command will download 10 files. The first one is the 10.jpg file from the above URL, and the next 9 will increase with the step value of 1._

**Check Whether a Site is Down**
* curl -Is https://www.twitter.com -L | grep HTTP/
* curl -Is https://www.facebook.com -L | head -n 1

**Transferring Files**
* cat textfile.txt | curl -F 'clbin=<-' https://clbin.com
* curl -F 'clbin=@image.png' https://clbin.com
* curl -sIL http://xyz.ly/1lTcaiu | grep ^Location;
* curl --upload-file bunnies.jpg https://transfer.sh/bunnies.jpg
* curl -i -F filedata=@/tmp/hello.txt -F filedata=@/tmp/hello2.txt https://transfer.sh/

**Encrypt the file using GPG and upload it to transfer.sh**
*cat test.txt|gpg -ac -o-|curl -X PUT --upload-file "-" https://transfer.sh/test.txt
**Command to to download this file and decrypt it.**
* curl https://transfer.sh/1h4tfs/test.txt|gpg -o- > test.txt

**Get the HTTP Headers of a Web Page**
* curl -I --http2 https://www.ubuntu.com/

**Use Proxy with Curl**
* curl -x 192.168.99.1:8888 https://example.com/
* curl -U user:passphrase -x 192.168.99.1:8888 https://example.com/

#  Monitoring storage space and disk usage
- du - estimate file space usage
  **du-sh**

- df - report file system disk space usage
  **df–-total  -h**

## Listing hardware information

- dmidecode - BIOS
- lshw - list hardware
- lspci - list all PCI devices
- lsusb - list USB devices
- dmidecode - DMI table decoder
- lsdev - display information about installed hardware
- lsusb - list USB devices
- lspci - list all PCI devices
- lsblk - list block devices
- dmesg - print or control the kernel ring buffer
- lpr - print files
- lpq - show printer queue status
- lsmod - Show the status of modules in the Linux Kernel
- insmod - Simple program to insert a module into the Linux Kernel
- modprobe - Add and remove modules from the Linux Kernel
- modinfo - Show information about a Linux Kernel module
- rmmod - Simple program to remove a module from the Linux Kernel
- depmod - Generate modules.dep and map files.

## Diagnostic tools
- nmtui - Text User Interface for controlling NetworkManager
- nmcli - command-line tool for controlling NetworkManager
- iwconfig - configure a wireless network interface
- ss - another utility to investigate sockets


## CPU monitoring and configuration
- /proc/cpuinfo - CPU info
- lscpu - display information about the CPU architecture
- uptime - Tell how long the system has been running.
- sysctl - configure kernel parameters at runtime

## Logs
- logrotate ‐ rotates, compresses, and mails system logs

##  Archive and restore utilities
- tar

    **tar -czvf name-of-archive.tar.gz /path/to/directory-or-file**

    -c: Create an archive.
    -x: --extract
    -z: Compress the archive with gzip.
    -v: Display progress in the terminal while creating the archive, also known as “verbose” mode.
    -f: Allows you to specify the filename of the archive.

**Run "tar -czvf (archive name).tar.gz (pathtofile)” in the Terminal to compress a file or folder. To extract an archive to the current folder, run the command “tar -xzvf (archive file)".**

- cpio
    
    **cpio -o < name-list > archive**
    **cpio -ov < name-list > archive**
 
    **cpio -iv < archive**
   
    -i, –extract: Extract files from an archive and it runs only in copy-in mode.
    -o, –create: Create the archive and it runs only in copy-out mode.
    -p, –pass-through: Run in copy-pass mode.
    -t, –list: Print a table of contents of all the inputs present.
    -v, –verbose: List the files processed in a particular task.

- dd - convert and copy a file

1.    To backup the entire hard disk:          # **dd if=/dev/sda of=/dev/sdb** / #**dd if=/dev/sda of=/dev/sdb conv=noerror, sync**
2.    To backup a Partition:                   # **dd if=/dev/hda1 of=~/partition.img**
3.    To create an image of a Hard Disk :      # **dd if=/dev/hda of=~/hdadisk.img**
4.    To restore using the Hard Disk Image :   # **dd if=hdadisk.img of=/dev/hdb**
5.    To create CDROM Backup:                  # **dd if=/dev/cdrom of=tgsservice.iso bs=2048**
  

## Compression
- gzip

- xz

- bzip2

- zip

## Bash
* history - GNU History Library - ` history -c ` - To Clear History


## DPKG

*  sudo dpkg -i **cav-linux_x86.deb**

sudo dpkg -i cav-linux_x86.deb
Selecting previously unselected package cav-linux:i386.
(Reading database ... 211914 files and directories currently installed.)
Preparing to unpack cav-linux_x86.deb ...
**Unpacking cav-linux:i386** (1.1.268025-1) ...
Setting up cav-linux:i386 (1.1.268025-1) ...


*  dpkg --get-selections 

   dpkg --get-selections | **grep cav**
>> cav-linux:i386	


*  sudo dpkg -P **cav-linux:i386**


## APT 













