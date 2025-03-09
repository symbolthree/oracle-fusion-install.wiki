# VMWare Virtual Machines

- All virtual machines must set the system clock **10 years** before your current time.
- Set the system clock by booting the VM to BIOS (`power on to firmware`), and change the `System Date` to year 2015.

![image](https://github.com/user-attachments/assets/7e35cc99-b22b-40e5-8a4d-bf38d952fa79)

- In the VMX file for all virtual machines, all the time synchronization parameters must set to `FALSE`.

```
tools.syncTime = "FALSE"
time.synchronize.continue = "FALSE"
time.synchronize.restore = "FALSE"
time.synchronize.resume.disk = "FALSE"
time.synchronize.shrink = "FALSE"
time.synchronize.tools.startup = "FALSE"
```

- For Windows OS (`FADB`, `CLIENT`), turn off the `Synchronize with Internet time server`.

![image](https://github.com/user-attachments/assets/65fa4d4f-321d-42a8-a813-766135d5665f)

- For Linux OS (`FAIDM`, `FUSION`), turn off the `ntp` service:
```
service ntpd stop
chkconfig ntpd off
rm /etc/ntp.conf
```

## Linux Installation
- Since CentOS Linux was killed by Redhat and IBM, you can only download the ISO image from alternative channels.  One of the most reliable sites is from Internet Archive `archive.org`:
https://archive.org/details/linux-centos-5.11-x86-64

- Install the OS with `Server - GUI` options.  Take all the default settings

![image](https://github.com/user-attachments/assets/147e1305-61e6-41f5-9572-0494491136d9)

- Turn off `SELinux` and `Firewall` during installation. 

