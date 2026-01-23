## basic linux commands  
  
# File and Directory Operations:  
  
pwd: Print Working Directory.  
ls: List files and directories.  
cd: Change Directory.  
touch: Create an empty file.  
mkdir: Create a directory.  
rmdir: Remove an empty directory.  
rm: Remove files or directories.  
cp: Copy files or directories.  
mv: Move or rename files/directories.  
find: Search for files and directories.  
tree: Display directory structure.  
ln: Create symbolic links.  

# File Viewing and Manipulation:  

cat: Concatenate and display file content.  
more/less: View files page by page.  
head/tail: Display the beginning/end of a file.  
grep: Search for text in files.  
sed: Stream Editor — Text manipulation.  
awk: Text processing and pattern matching.  
sort: Sort lines of text files.  
wc: Word, line, character, and byte count.  
# User and Permissions:  
  
useradd/userdel: Add/delete user accounts.  
passwd: Change user passwords.  
groupadd/groupdel: Add/delete user groups.  
id: Display user and group information.  
chmod: Change file permissions.  
chown: Change file ownership.  
chgrp: Change group ownership of files.  
sudo: Execute commands with superuser privileges.  
  
# Process and System Management:  
  
ps: List running processes.  
top: Monitor system processes.  
kill: Terminate processes.  
systemctl: Manage system services.  
df: Display disk space usage.  
du: Display directory space usage.  
free: Display system memory usage.  
uptime: Display system uptime.  
nice: Set process priority.  
  
# Networking:  
  
ifconfig/ip: Display network configuration.  
netstat: Network statistics.  
ss: Socket statistics.  
ping: Test network connectivity.  
traceroute: Trace the route packets take to a network host.  
telnet: Connect to remote hosts.  
ssh: Securely connect to remote servers.  
scp: Securely copy files between hosts.  
curl/wget: Download files from the internet.  
    
# Logs and Troubleshooting:  
  
journalctl: View system logs.  
tail/grep log files for troubleshooting.   
dmesg: Display kernel messages.  
strace: Trace system calls and signals.  
lsof: List open files and processes.  
nc: Netcat — Network utility for reading/writing to network connections.  
tcpdump: Network packet analyzer.  
  
# Package Management:  
  
yum/dnf: Package management on RHEL-based systems.  
rpm: Package management tool for RPM packages.  
yum list/dnf list: List installed packages.  
yum install/dnf install: Install packages.  
yum remove/dnf remove: Remove packages.  
yum update/dnf update: Update packages.  
yum search/dnf search: Search package repositories.  
  
# Text Processing and Manipulation:  
  
awk: Text processing and pattern matching.  
sed: Stream Editor — Text manipulation.  
cut: Remove sections from lines of files.  
join: Join lines of two files on a common field.  
split: Split a file into pieces.  
paste: Merge lines of files.  
rev: Reverse lines character-wise.  
uniq: Remove duplicate lines from sorted files.  
diff: Compare files line by line.  
  
# Compression and Archiving:    
  
tar: Tape Archive — Compress and archive files.  
gzip/gunzip: Compress/decompress files.  
bzip2/bunzip2: Compress/decompress files using bzip2.  
zip/unzip: Create/extract ZIP archives.  
xz/unxz: Compress/decompress files using xz.  
  
# Monitoring and Resource Usage:  
  
iotop: Monitor I/O usage by processes.  
atop: Advanced system performance monitor.  
vmstat: Virtual Memory Statistics.  
sar: System activity report.  
nmon: Performance monitoring tool.  
iftop: Network bandwidth monitoring.  
    
# Users and Groups:  
  
who: Display who is logged in.  
w: Display who is logged in and what they are doing.  
last: Show last logged in users.  
whoami: Display the current username.  
su: Switch user or become a superuser.  
groups: List user’s group memberships.  
newgrp: Change the effective group ID.    
id: Display user and group information.  
chpasswd: Change passwords in batch mode.  
     
# Disk and Filesystem Operations:  
  
mount/umount: Mount/Unmount filesystems.  
fdisk: Disk partitioning utility.  
parted/gparted: Partition editor.  
mkfs: Create a filesystem.  
du: Display directory space usage.  
ncdu: Disk usage analyzer with an ncurses interface.  
sync: Synchronize cached writes to disk.    
badblocks: Check for bad blocks on a storage device.  
quota: User and group disk usage quotas.  
df: Display disk space usage.  
system-config-firewall: Configure the firewall settings.  
