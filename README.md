# rocky-linux-admin-lab

This is a Rocky Linux admin lab, a good precursor project to a more Enterprise administration lab with more features

Rocky Linux download: https://rockylinux.org/download   
Downloaded Rocky Linux 9

# Setup
Name: Rocky Linux Lab   
Rocky 9 ISO 
Type: Linux with Red Selected   
Memory: 8192    
60 GB of disk   
NAT for Adapter 1   
Host only for Adapter 2 

After those inputs get Rocky Linux up which will take a few minutes.    
![Linux](./images/linux.png)    
Then run ip a in the terminal to get the address for enp0s8. After that run ping -c 3 google.com to check for network connectivity. 
After verifying, SSH into the Rocky Linux instance mainly so I don't have to escape out of the VM repeatealy.    
Then run sudo dnf update -y to update the system, then run sudo dnf install -y vim tar bash-completion net-tools bind-utils lsof. After that its time for the administration site of it.    

# Administration
We are going to create a user by typing sudo useradd -m -s /bin/bash alice, then type sudo passwd alice to give her a password. 
Then type sudo groupadd developers to create the developers group, then add alice to the group by typing sudo usermod -aG developers alice, then verify by running id alice and getent group developers to verify group membership for alice:   
![Alice](./images/alice.png)    
To change the status of alice's account, lock by typing sudo usermod -L alice, to see status run sudo passwd -S alice, to unlock run sudo usermod -U alice, to change password run sudo chage -l alice, to set a password change date run sudo chage -M 90 alice.   
To verify alice can be reached type su - alice and it will switch to her.   
![Alice1](./images/alice1.png)  
What is being checked here is that /etc/passwd stores the password, /etc/shadow hashes the password so passwords can stay here, and /etc/group shows group membership.  
Delete the alice user and lets move on to file permissions. 

Lets create a folder called /srv/project by typing sudo mkdir -p /srv/project with /srv/ as the parent folder. Then add the devs group by typing sudo groupadd devs, then create a user by running sudo useradd -m -G devs bob with -m creating the user's directory.   
Then create another user that won't be added to devs called carol, then change the ownership of the folder to the devs by running sudo chown root:devs /srv/project and then permissions with sudo chmod 2770 /srv/project and then run ls -ld /srv/project to verify:  
![Root](./images/root.png)  
To test out the permissons run these commands:  
![Test](./images/test.png)  
Then another test as well after creating f.txt by typing touch f.txt:   
![Test1](./images/test1.png)    
This second test functions by changing permissions to add the ability to write for the owner of the file, which is the non-number form of 640.  
Then set up by only allowing users to delete their files:   
sudo mkdir /shared && sudo chmod 1777 /shared which creates the folder and assigns the permissions. 
sudo -u bob touch /shared/bobfile which gives bob ownership and ability to write to it. 
Then sudo -u carol rm /shared/bobfile which will deny carol from deleting it.   
![Deny](./images/deny.png)  
For setting ACLs run sudo setfacl -m u:carol:rw /srv/project which will grant carol read and write access to the folder.    
Then run getfacl /srv/project to see the setup and then run sudo -u carol ls /srv/project to verify:    
![Verify](./images/verify.png)  

To test this run name -l /srvproject/bob.txt to check and show permissions in the directory:    
![Check](./images/check.png)    

Now lets move on to services by installing httpd with sudo dnf install -y httpd, then enable with sudo systemctl enable --now httpd and then check the status iwth systemctl status httpd and check the enabled status by running systemctl is-enabled httpd, restart with sudo systemctl restart httpd, reload with sudo systemctl reload httpd and stop with sudo systemctl stop httpd.   
Then create a service:  
![Service](./images/service.png)    
Then run these commands to reload the daemon and enable hello:  
![Hello](./images/hello.png)    

Now lets move on to logs with journalctl by running journalctl -u httpd:    
![Log](./images/log.png)    
Then run journalctl -p err -b to see errors since boot and journalctl --since "1 hour ago" to see errors from the past hour.    
Then run journalctl -b -l to see stuff from the previous boot then run journalctl --disk-usage to see disk usage taken up.  
To make log persist across boots run sudo mkdir -p /var/log/journal && sudo systemctl restart systemd-journald. 
For a break fix Linux scenario: 
sudo cp /etc/httpd/conf/httpd.conf /root/httpd.conf.bak 
sudo sed -i '1i BadDirective on' /etc/httpd/conf/httpd.conf to transform and search for the BadDirective portion.   
Then run sudo systemctl restart httpd and get the error code:   
![Error](./images/error.png)    
Reason for the error is that BadDirective was turned on.    
Running sudo systemctl status httpd shows that the service has failed in active status. 
Then run journalctl -xeu httpd to view the error cause: 
![Error1](./images/error1.png)  
Running sudo httpd -t confirms it as well:  
![Confirm](./images/confirm.png)    
With that out of the way fix by running sudo cp /root/httpd.conf.bak /etc/httpd/conf/httpd.conf and restart httpd.  

Now its time to move on to SSH, harden it by first typing sudo nano /etc/ssh/sshd_config.d/99-hardening.conf and adding in it:  
PermitRootLogin No  
PasswordAuthentication No
AllowUsers No   
Save it and type sudo sshd -t to validate it and restart sshd by running sudo systemctl restart sshd and then open up another WSL and try to ssh into it:   
![Validate](./images/validate.png)  
Then to test port forwarding, in Rocky or WSL run sudo systemctl enable --now cockpit.socket, after running run ssh -L 8080:localhost:80 jon@192.168.56.123 and see a permission denied error but still got in somehow. Then type in a browswer http://localhost:8080 to see it work:   
![Test2](./images/test2.png)    

Now its time to move on to storage and parition.    
Start by running lsblk to see the second disk or sdb, then start a plain partition of it by running sudo fdisk /dev/sdb:    
![Disk](./images/disk.png)  
Then type n for command, p for primary partition, 1 for partition number, enter for first sector for default staring space, last sector with +2G. Then create a second partition by doing n once again along with p, then choose 2, enter for both first and last sector, type p for partition info review, and then w to save it.  
Then run lsblk to confirm it:   
![DIsk1](./images/disk1.png)    
Then run sudo mkfs.xfs /dev/sdb1 which will create a high performance XFS journaling system for the partition, then run df -h /data to see the space being taken up on the disk.    
To establish persistance run sudo blkid /dev/sdb1 and save the UUID created, then run echo 'UUID=<paste-uuid>  /data  xfs  defaults  0 0' | sudo tee -a /etc/fstab. Which will save the UUID to xfs and appends it to /etc/fstab, then run sudo systemctl daemon-reload to reload it. Then test by running sudo umount /data && sudo mount -a but if it throws this error:  
![Error2](./images/error2.png)  
Type: sudo sed -i '/\/data/s/[<>]//g' /etc/fstab to strip either < or > from the line, run tail -3 /etc/fstab to confirm, then to test restart the daemon with sudo systemctl daemon-reload, then mount with sudo mount -a and check with df -h /data to verify mount status.   
For the second partition lets set up LVM by running sudo pvcreate /dev/sdb2.    
Type sudo pvcreate /dev/sdb2, then sudo vgcreate vg_data /dev/sdb2, then sudo lvcreate -L 1G -n lv_app vg_data, then run sudo mkfs.xfs /dev/vg_data/lv_app. vgcreate makes volume creates, pvcreate creates physical, while lvcreate creates local. 
Then run sod mkdir /app && sudo mount /dev/vg_data/lv_app /app, then run sudo pvs; sudo vgs; sudo lvs to verify and show:   
![Group](./images/group.png)    
To extend it run sudo lvextend -L +1G -r /dev/vg_data/lv_app and then run df -h /app, then reboot and verify that /data is still mounted on sdb1:   
![Data](./images/data.png)  

Up next is package management with DNF  
Start by running dnf search nginx to search for nginx:  
![Nginx](./images/nginx.png)    
Then do dnf info nginx to gather the current version of Nginx:  
![Info](./images/info.png)  
And de-install and reinstall and check history by running dnf history to see the history of it. 
Then run sudo dnf history undo id based off the id list from running history and run it.    
Then run dnf repolist to get a idea of the repos within the system. 
Next run sudo provides /usr/bin/dig to see which packages are owning specific files.    
Next run sudo dnf install -y epel-release to install extra packages for enterprise versions of Linux.   
Check for updates with dnf check-update and clean with sudo dnf clean all.  

Up next is firewalld management with some automation behind it. 
