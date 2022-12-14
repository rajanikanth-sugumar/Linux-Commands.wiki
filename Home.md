# Welcome to the Linux-Commands wiki!

**mv – move (or rename) files / move directory**

-i, --interactive prompt before overwriting
-f, --force do not prompt before overwriting
-n, --no-clobber do not overwrite an existing file

 
**cp - copy files and directories**

-s, --symbolic-link make symbolic links instead of copying
-l, --link hard link files instead of copying
-R, -r, --recursive copy directories recursively
-i, --interactive prompt before overwriting (overrides a previous -n option)

**rm     – remove files or directories**

-f, --force ignore nonexistent files, never prompt
-r, -R, --recursive remove directories and their contents recursively
-i    prompt before every removal
-I     prompt once before removing more than three files, or when removing recursively. Less intrusive than -i, while still giving protection against most mistakes.

cat   – concatenate files and print on the standard output

-n, --number number all output lines
-s, --squeeze-blank suppress repeated empty output lines

head – output the first part of files
Print the first 10 lines of each FILE to standard output.

tail – output the last part of files
Print the last 10 lines of each FILE to standard output.

Find Command

To run a case-insensitive search, change the -name option with -iname:

find /home/linuxize -type f -name document.pdf
find /home/linuxize -type f -iname document.pdf
f: a regular file
d: directory
l: symbolic link
c: character devices
b: block devices
p: named pipe (FIFO)
s: socket

For instance, to find all directories in the current working directory, you would use:

find . -type d

The common example would be to recursively change the website file permissions to 644 and directory permissions to 755 using the chmod command:

find /var/www/my_website -type d -exec chmod 0755 {} \;
find /var/www/my_website -type f -exec chmod 0644 {} \;
find /var/log/nginx -type f -name '*.log.gz'
find /etc/dovecot/conf.d -name "*.conf" -mtime 5
find /var/log/ -name `*. temp` -delete

Process

ps -e | grep chromium
ps -ef | grep $USER
ps aux | grep artha

Linux Admin Commands

1)  useradd/adduser
2) deluser/userdel
3) passwd – change user password

sudo dpkg -i teamviewer.deb

apt remove
apt purge
apt search

UFW
sudo ufw status numbered verbose
sudo ufw status numbered
sudo ufw insert 1 deny from 182.254.0.0/16 to any
sudo ufw insert 1 deny from 182.254.0.0/16 to any
sudo ufw insert 1 deny from 123.58.0.0/16 to any
sudo ufw deny from 15.15.15.51
sudo ufw delete 3
sudo ufw allow ssh
sudo ufw insert 13 allow 'Nginx HTTP'
systemctl status nginx


Wget
wget -O [file_name] [URL]
wget -mk -w 20 http://www.example.com/

-m turn on mirroring
-k make links suitable for local browsing
-w wait 20 seconds between each download. This is to avoid placing extra strain on the remote server.

wget -b http://archlinux.mirrors.uk2.net/iso/2016.09.03/archlinux-2016.09.03-dual.iso

curl
curl -sIL http://buff.ly/1lTcZSM | grep ^Location;

curl http://wttr.in/LOCATION

External IP

curl ipinfo.io
curl -s https://4.ifcfg.me
curl -s http://whatismyip.akamai.com
curl ifconfig.me
curl -s icanhazip.com

Any external IP

curl ipinfo.io/207.46.13.41
curl ifconfig.me/207.46.13.41

Download Files

curl -O -C - https://www.linuxvoice.com/issues/016/Linux-Voice-Issue-016.pdf

Download multiple files

curl -O file1.txt -O file2.pdf -O file3.zip

Check If a Website Is Down
curl -Is https://www.twitter.com -L | grep HTTP/

clbin

cat textfile.txt | curl -F 'clbin=<-' https://clbin.com

It also supports image uploads (PNG, JPG, and GIF):

curl -F 'clbin=@image.png' https://clbin.com

https://clbin.com/

Expand Shortened URLs
curl -sIL http://buff.ly/1lTcZSM | grep ^Location;

transfer,sh

curl --upload-file bunnies.jpg https://transfer.sh/bunnies.jpg
curl -i -F filedata=@/tmp/hello.txt -F filedata=@/tmp/hello2.txt https://transfer.sh/

Monitoring storage space and disk usage

du-sh
Summarize disk usage of each FILE, recursively for directories.
Show information about the file system on which each FILE resides, or all file systems by default.
df–-total  -h

Listing hardware information

- lspci

- lsusb

- dmidecode


