Contributed by @iMikeG6 (#163)
***
The following is an advanced Foreman like template and it works with Redhat 9 (plow) but it should also work with Rocky Linux 9 as well as Alma Linux, though, I didn't tried it with those distro. Maybe with some changes here and there, it should also work for RHEL/CentOS version 8.

The PXE data assume that you are using iPXE for bootp but if you're not using uefi, you can modify it for pxelinux. See below

First, here are the template variables:

Name | Description | Data | Type | Required
-- | -- | -- | -- | --
iface_name | Primary interface name (eth0) |   | Text String | Yes
ip | IP address (192.168.1.x) |   | IPv4 Address | Yes
netmask | Netmask (255.255.255.0) |   | IPv4 Address | Yes
gateway | Gateway (192.168.1.1) |   | IPv4 Address | Yes
nameservers | Name servers ip (192.168.1.1,192.168.1.2) |   | Text String | Yes
domain | Domain / Search (domain.com) |   | Text String | Yes
bond_iface_name | Bond interface name (bond0) |   | Text String | No
bond_members | Bond interface members name (eth0,eth1) |   | Text String | No
bond_mode | Bond mode (active-backup,primary=eth0) |   | Text String | No
pxe_static_ip | Enable pxeboot with static IP | No\|Yes | Select Option | No
root_password | root password (should be encrypted using 'openssl passwd -6') |   | Text String | No
keyboard | Keyboard layout (us) |   | Text String | No
packages | Additonal packages to install |   | Multi-Line Text Data | No
rhel_subscription_org | Redhat subscription organization |   | Text String | No
rhel_subscription_key | Redhat subscription key |   | Text String | No
ntpservers | NTP servers addresses (0.pool.ntp.org,1.pool.ntp.org) |   | Text String | No
emailadmin | Admin email address to send root mail to |   | Text String | No
remote_ssh_user | Remote ssh user (myuser) |   | Text String | No
remote_ssh_keys | Public SSH authorized keys |   | Multi-Line Text Data | No
selinux | Enable Selinux | Yes\|No | Select Option | No
puppet | Enable Puppet agent | No\|Yes | Select Option | No
install_disk | Install system on disk device name (sda) |   | Text String | No
remove_install_logs | Remove install logs | No\|Yes | Select Option | No
wipefs | Erase all previous filesystems/partitions or raid signatures | Yes\|No | Select Option | Yes


**PXE Data (only for use with pxelinux):**
```
#!pxelinux
default install
prompt 0
timeout 50

menu title PXE Boot
menu tabmsg Press [Tab] to edit arguments

{% block label %}
label install
 menu default
 menu label Install {{ getServerInfo('image') }} on {{ getServerInfo('name') }}
 kernel rhel9/vmlinuz
 append initrd=rhel9/initrd.img ip=dhcp nameserver=nameserver={{ nameservers|replace({"\n": "", "\r": ",", " ": ","})|split(',')|first}} inst.ks={{ getScriptURL() }} BOOTIF=01-{{ getServerInfo('mac')|replace({':': '-'}) }} ks.sendmac inst.ks.sendmac
 ipappend 2
{% endblock %}
```

**PXE Data (iPXE):**
```
#!ipxe

set base http://ks.domain.com/redhat/9AS/os

{% if pxe_static_ip == "Yes" and bond_iface_name and bond_members and bond_mode and ip and netmask and gateway and nameservers %}
kernel ${base}/images/pxeboot/vmlinuz initrd=initrd.img inst.repo=${base} inst.ks={{ getScriptURL() }} BOOTIF=01-{{ getServerInfo('mac')|replace({':': '-'}) }} ks.sendmac inst.ks.sendmac ip={{ ip }}::{{ gateway }}:{{ netmask }}:{{ getServerInfo('name') }}:{{ bond_iface_name}}:{{ bond_members|replace({"\n": "", "\r": ",", " ": ","}) }}:mode={{ getVariable('bond_mode') }} nameserver={{ nameservers|replace({"\n": "", "\r": ",", " ": ","})|split(',')|first}} ksdevice=bootif
{% elseif pxe_static_ip == "Yes" and iface_name and ip and netmask and gateway and nameservers %}
kernel ${base}/images/pxeboot/vmlinuz initrd=initrd.img inst.repo=${base} inst.ks={{ getScriptURL() }} BOOTIF=01-{{ getServerInfo('mac')|replace({':': '-'}) }} ks.sendmac inst.ks.sendmac ip={{ ip }}::{{ gateway }}:{{ netmask }}:{{ getServerInfo('name') }}:{{ iface_name }}:none nameserver={{ nameservers|replace({"\n": "", "\r": ",", " ": ","})|split(',')|first}} ksdevice=bootif
{% else %}
kernel ${base}/images/pxeboot/vmlinuz initrd=initrd.img inst.repo=${base} inst.ks={{ getScriptURL() }}
{% endif %}
initrd ${base}/images/pxeboot/initrd.img
imgstat
boot
```

**Kickstart/Preseed Data:**
```
%pre
{% if wipefs == "Yes" %}
udevadm settle
dmsetup remove_all

# De-activate any exiting Volume Groups
vgchange -an system
vgchange -an os
vgchange -an data
vgchange -an rhel

# Clear software raid devices if any
raid_devices=$(mktemp /tmp/mdstat.XXXXXXXXX)
cat /proc/mdstat | grep ^md | cut -d : -f 1 > $raid_devices

if [ -s $raid_devices ];then
   for raid in `cat $raid_devices`;do
       wipefs -f -a /dev/$raid
       mdadm --stop -f /dev/$raid
       if [ $? != "0" ];then
          udevadm settle
          dmsetup remove_all
          mdadm --stop -f /dev/$raid
       fi
   done
else
   echo "All raid devices are cleared"
fi

rm -vf $raid_devices

# Wipe any partitions if found
available_disks=$(mktemp /tmp/disks.XXXXXXXXX)
ls -r /dev/sd* > $available_disks

for disk in `cat $available_disks`;do
   wipefs -f -a $disk
done

rm -vf $available_disks
{% endif %}
%end

### Performs the kickstart installation in text mode.
### By default, kickstart installations are performed in graphical mode.
text

### Accepts the End User License Agreement.
eula --agreed

{% block installsource %}
### Installs from
url --url http://ks.domain.com/redhat/9AS/os
{% endblock %}

### Sets the language to use during installation and the default language to use on the installed system.
lang en_US.UTF-8

### Sets the default keyboard type for the system.
keyboard --vckeymap={{ keyboard|default('us')  }} --xlayouts={{ keyboard|default('us')  }}

### Sets the system time zone.
{% if ntpservers %}
{% for ntpserver in ntpservers|split(',') %}
timesource --ntp-server={{ ntpserver }}
{% endfor %}
{% else %}
timesource --ntp-server=0.pool.ntp.org
timesource --ntp-server=1.pool.ntp.org
{% endif %}
timezone Europe/Zurich --utc

{% block network %}
{% if bond_iface_name and bond_members and bond_mode and ip and netmask and gateway and nameservers %}
network --noipv6 --bootproto=static --ip={{ getVariable('ip') }} --netmask={{ getVariable('netmask') }} --gateway={{ getVariable('gateway') }} --nameserver={{ nameservers|replace({"\n": "", "\r": ",", " ": ","}) }} --device={{ getVariable('bond_iface_name') }} --bondslaves={{ bond_members|replace({"\n": "", "\r": ",", " ": ","}) }} --bondopts=mode={{ getVariable('bond_mode') }} --hostname={{ getServerInfo('name') }} --activate
{% for member in bond_members|split(',') %}
network --noipv6 --noipv4 --device={{ member }} --onboot=no --no-activate
{% endfor %}
{% elseif ip and netmask and gateway and nameservers %}
network --noipv6 --bootproto=static --ip={{ getVariable('ip') }} --netmask={{ getVariable('netmask') }} --gateway={{ getVariable('gateway') }} --nameserver={{ nameservers|replace({"\n": "", "\r": ",", " ": ","}) }} --hostname={{ getServerInfo('name') }} --device={{ getServerInfo('mac') }} --bindto=mac
{% else %}
network --bootproto=dhcp --hostname={{ getServerInfo('name') }}
{% endif %}
{% endblock %}

### Root password (Default is: admin)
rootpw --iscrypted {{ root_password|default('$6$OpP07KPb4vK1q7RT$FEhgJKEIlVH2oKaIFhAqs9HOFslGfKqs1DSTrLgHaJ.BWruYgDAAkFZDXcZNn06c6zj3Yq5NXmS4Lqckd5y.8/') }}

### Do not configure X on the installed system.
skipx

{% block firewall %}
### Configure firewall settings for the system.
### --enabled reject incoming connections that are not in response to outbound requests
### --ssh   allow sshd service through the firewall
firewall --enabled --service=ssh
{% endblock %}

{% block authselect %}
### Sets up the authentication options for the system.
### The SSDD profile sets sha512 to hash passwords. Passwords are shadowed by default
### See the manual page for authselect-profile for a complete list of possible options.
authselect --enableshadow --passalgo=sha512 --kickstart select sssd
{% endblock %}

{% block selinux %}
{% if selinux == "Yes" %}
selinux --enforcing
{% else %}
selinux --disabled
{% endif %}
{% endblock %}

{% block partition %}
### Sets how the boot loader should be installed.
{% if install_disk %}
bootloader --location=mbr --boot-drive={{install_disk}} --append="nofb quiet splash=quiet" 
{% else %}
bootloader --location=mbr --boot-drive=sda --append="nofb quiet splash=quiet" 
{% endif %}

### Initialize any invalid partition tables found on disks.
zerombr

### Removes partitions from the system, prior to creation of new partitions.
### By default, no partitions are removed.
### --linux erases all Linux partitions.
### --initlabel Initializes a disk (or disks) by creating a default disk label for all disks in their respective architecture.
{% if install_disk %}
clearpart --all --initlabel --drives={{install_disk}}
ignoredisk --only-use={{install_disk}}
{% else %}
clearpart --all --initlabel --drives=sda
{% endif %}

### Create primary system partitions.

# /!\ This partitioning require a disk size that has at least 80Gb /!\

part /boot --fstype xfs --size=1024 --label=BOOTFS
part /boot/efi --fstype vfat --size=1024 --label=EFIFS
part pv.01 --size=100 --grow

### Create logical volumes
volgroup rhel --pesize=4096 pv.01

logvol swap --fstype swap --name=lv_swap --vgname=rhel --size=4096 --label=SWAPFS
logvol / --fstype xfs --name=lv_root --vgname=rhel --size=12288 --label=ROOTFS
logvol /home --fstype xfs --name=lv_home --vgname=rhel --size=4096 --label=HOMEFS --fsoptions="nodev,nosuid"
logvol /opt --fstype xfs --name=lv_opt --vgname=rhel --size=8192 --label=OPTFS --fsoptions="nodev"
logvol /tmp --fstype xfs --name=lv_tmp --vgname=rhel --size=10240 --label=TMPFS --fsoptions="nodev,noexec,nosuid"
logvol /var/log --fstype xfs --name=lv_log --vgname=rhel --size=10240 --label=LOGFS --fsoptions="nodev,noexec,nosuid"
logvol /var/log/audit --fstype xfs --name=lv_audit --vgname=rhel --size=4096 --label=AUDITFS --fsoptions="nodev,noexec,nosuid"
logvol /var --fstype xfs --name=lv_var --vgname=rhel --size=20480 --label=VARFS --fsoptions="nodev"
{% endblock %}

{% block systempackages %}
%packages --ignoremissing --excludedocs
@core
@^minimal-environment
iotop
nfs-utils
setroubleshoot
system-storage-manager
traceroute
telnet
net-tools
kexec-tools
chrony
perl
wget
curl
cloud-init
vim
%end
{% endblock %}

{% block syspurpose %}
{% if rhel_subscription_org and rhel_subscription_key %}
### System Purpose
syspurpose --role="Red Hat Enterprise Linux Server"
syspurpose --sla="Standard"
syspurpose --usage="Production"
{% endif %}
{% endblock %}

%pre-install
wget -qO /dev/null "{{ getLogUrl('info', 'Started "PRE-INSTALL"') }}"
%end

%post --log=/root/post-install.log

echo "Start post installation process"
wget -qO /dev/null "{{ getLogUrl('info', 'Started "POST"') }}"

# Sync time
echo "Updating system time"
chronyc makestep
hwclock --systohc

{% block subscriptionmanager %}
echo "Subscribing to RHEL"
{% if rhel_subscription_org and rhel_subscription_key %}
subscription-manager register --org={{ rhel_subscription_org }} --activationkey={{ rhel_subscription_key }}
subscription-manager repos --enable codeready-builder-for-rhel-9-x86_64-rpms
{% endif %}
{% endblock %}

{% block epelrepo %}
echo "Install epel repo"
dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
{% endblock %}

{% block cloudinit %}
echo "Get cloud-init config"
wget -qO /etc/cloud/cloud.cfg.d/10_post-install.cfg -Y off {{ getPostInstallURL() }}
{% endblock %}

{% block packages %}
{% if packages %}
echo "Install additional packages"
dnf -y install {{ packages|replace({"\n": "", "\r": " "}) }}
{% endif %}
dnf makecache
dnf -y update
{% endblock %}

{% block aliases %}
{% if emailadmin %}
echo "Set email admin alias"
cat <<EOF >>/etc/aliases
root:           {{ emailadmin }}
EOF
newaliases
{% endif %}
{% endblock %}

{% block ndns %}
echo "Disable auto-update of /etc/resolv.conf by NetworManager"
echo -e "[main]\ndns=none" > /etc/NetworkManager/conf.d/99-local.conf
{% endblock %}

{% block resolvconf %}
echo "Set default domain"
echo "search {{ domain|default('domain.com')}}" >> /etc/resolv.conf
{% endblock %}

{% block hosts %}
{% if ip and domain %}
echo "Set {{ getServerInfo('name') }}.{{ domain }} to /etc/hosts"
echo "{{ ip }} {{ getServerInfo('name') }}.{{ domain }} {{ getServerInfo('name') }}" >> /etc/hosts
{% endif%}
{% endblock %}

{% block authorizedkeys %}
echo "Configure SSH authorized_keys"
{% if remote_ssh_user and remote_ssh_keys %}
user_exists=false
getent passwd {{ remote_ssh_user }} >/dev/null 2>&1 && user_exists=true

{%  if ssh_user != 'root' %}
{% set home_dir="/home" %}
if ! $user_exists; then
useradd -m {{ remote_ssh_user }} && user_exists=true
fi
{% endif %}

if $user_exists; then
mkdir -p "{{home_dir}}/{{ remote_ssh_user }}/.ssh"
cat << EOF >> {{home_dir}}/{{ remote_ssh_user }}/.ssh/authorized_keys
{{ remote_ssh_keys }}
EOF
chmod 0700 "{{home_dir}}/{{ remote_ssh_user }}/.ssh"
chmod 0600 "{{home_dir}}/{{ remote_ssh_user }}/.ssh/authorized_keys"
chown -R "{{ remote_ssh_user }}" "{{home_dir}}/{{ remote_ssh_user }}/.ssh"
{% if selinux == "Yes" %}
command -v restorecon && restorecon -RvF "{{home_dir}}/{{ remote_ssh_user }}/.ssh" || true
{% endif %}
{%  if ssh_user != 'root' %}
cat << EOF > /etc/sudoers.d/20_{{ remote_ssh_user }}
{{ remote_ssh_user }} ALL = (root) NOPASSWD : ALL
Defaults:{{ remote_ssh_user }} !requiretty
EOF
{% endif %}
fi
{% endif %}
{% endblock %}

{% block puppet %}
{% if puppet == "Yes" %}
echo "Installing puppet agent"
curl -k https://puppet.domain.com/packages/current/install.bash | /usr/bin/sudo bash -s main:server=puppet.domain.com agent:certname={{ getServerInfo('name') }} agent:environment=production
{% endif %}
{% endblock %}

{% block selinuxautorelabel %}
{% if selinux == "Yes" %}
echo "Enforce complete relabel"
selinuxenabled && /bin/touch /.autorelabel
{% endif %}
{% endblock %}

# Enable locate database
/usr/bin/systemctl enable mlocate-updatedb.timer
/usr/bin/systemctl start mlocate-updatedb.timer

echo "Build done!"
wget -qO /dev/null "{{ getLogUrl('info', 'Ended "POST"') }}"

# Disable host provisioning after installation
echo "Disabling {{ getServerInfo('name') }} in host provisioning server"
wget -Y off -qO /dev/null {{ getServiceURL() }}/disable

sync
grub2-mkconfig
%end

### Reboot after the installation is complete.
reboot
```

**Post-install script:**
```
{% block cloudinit %}
### This yaml formated config file handles cloud-init config
disable_ec2_metadata: false
datasource_list: [ "ConfigDrive", "None"]
datasource:
  None:
    userdata_raw: |
      #!/bin/bash
      touch /etc/cloud/cloud-init.disabled
      touch /var/run/reboot-required
      rm -f /etc/cloud/cloud.cfg.d/10_post-install.cfg
{% if remove_install_logs == "Yes" %}
      rm -f /root/original-ks.cfg
      rm -f /root/anaconda-ks.cfg
      rm -f /root/post-install.log
{% endif %}
    metadata:
      instance-id: {{ getServerInfo('name') }}
      local-hostname: {{ getServerInfo('name') }}

network:
  config: disabled

{% endblock %}
```


***

This can be imported into the system using the following import string:

```json
{"name":"RHEL9","variables":{"iface_name":{"description":"","type":"string","required":true,"default":"","data":""},"ip":{"description":"","type":"ipv4","required":true,"default":""},"netmask":{"description":"","type":"ipv4","required":true,"default":""},"gateway":{"description":"","type":"ipv4","required":true,"default":""},"nameservers":{"description":"","type":"string","required":true,"default":"","data":""},"domain":{"description":"","type":"string","required":true,"default":"","data":""},"bond_iface_name":{"description":"","type":"string","required":false,"default":"","data":""},"bond_members":{"description":"","type":"string","required":false,"default":"","data":""},"bond_mode":{"description":"","type":"string","required":false,"default":"","data":""},"pxe_static_ip":{"description":"","type":"selectoption","required":false,"default":"","data":"No|Yes"},"root_password":{"description":"","type":"string","required":false,"default":"","data":""},"keyboard":{"description":"","type":"string","required":false,"default":"","data":""},"packages":{"description":"","type":"text","required":false,"default":""},"rhel_subscription_org":{"description":"","type":"string","required":false,"default":"","data":""},"rhel_subscription_key":{"description":"","type":"string","required":false,"default":"","data":""},"ntpservers":{"description":"","type":"string","required":false,"default":"","data":""},"emailadmin":{"description":"","type":"string","required":false,"default":"","data":""},"remote_ssh_user":{"description":"","type":"string","required":false,"default":"","data":""},"remote_ssh_keys":{"description":"","type":"text","required":false,"default":""},"selinux":{"description":"","type":"selectoption","required":false,"default":"","data":"Yes|No"},"puppet":{"description":"","type":"selectoption","required":false,"default":"","data":"No|Yes"},"install_disk":{"description":"","type":"string","required":false,"default":"","data":""},"remove_install_logs":{"description":"","type":"selectoption","required":false,"default":"","data":"No|Yes"},"wipefs":{"description":"","type":"selectoption","required":false,"default":"","data":"Yes|No"}},"pxedata":"#!pxelinux\r\ndefault install\r\nprompt 0\r\ntimeout 50\r\n\r\nmenu title PXE Boot\r\nmenu tabmsg Press [Tab] to edit arguments\r\n\r\n{% block label %}\r\nlabel install\r\n menu default\r\n menu label Install {{ getServerInfo('image') }} on {{ getServerInfo('name') }}\r\n kernel rhel9\/vmlinuz\r\n append initrd=rhel9\/initrd.img ip=dhcp nameserver=nameserver={{ nameservers|replace({\"\\n\": \"\", \"\\r\": \",\", \" \": \",\"})|split(',')|first}} inst.ks={{ getScriptURL() }} BOOTIF=01-{{ getServerInfo('mac')|replace({':': '-'}) }} ks.sendmac inst.ks.sendmac\r\n ipappend 2\r\n{% endblock %}","script":"%pre\r\n{% if wipefs == \"Yes\" %}\r\nudevadm settle\r\ndmsetup remove_all\r\n\r\n# De-activate any exiting Volume Groups\r\nvgchange -an system\r\nvgchange -an os\r\nvgchange -an data\r\nvgchange -an rhel\r\n\r\n# Clear software raid devices if any\r\nraid_devices=$(mktemp \/tmp\/mdstat.XXXXXXXXX)\r\ncat \/proc\/mdstat | grep ^md | cut -d : -f 1 > $raid_devices\r\n\r\nif [ -s $raid_devices ];then\r\n   for raid in `cat $raid_devices`;do\r\n       wipefs -f -a \/dev\/$raid\r\n       mdadm --stop -f \/dev\/$raid\r\n       if [ $? != \"0\" ];then\r\n          udevadm settle\r\n          dmsetup remove_all\r\n          mdadm --stop -f \/dev\/$raid\r\n       fi\r\n   done\r\nelse\r\n   echo \"All raid devices are cleared\"\r\nfi\r\n\r\nrm -vf $raid_devices\r\n\r\n# Wipe any partitions if found\r\navailable_disks=$(mktemp \/tmp\/disks.XXXXXXXXX)\r\nls -r \/dev\/sd* > $available_disks\r\n\r\nfor disk in `cat $available_disks`;do\r\n   wipefs -f -a $disk\r\ndone\r\n\r\nrm -vf $available_disks\r\n{% endif %}\r\n%end\r\n\r\n### Performs the kickstart installation in text mode.\r\n### By default, kickstart installations are performed in graphical mode.\r\ntext\r\n\r\n### Accepts the End User License Agreement.\r\neula --agreed\r\n\r\n{% block installsource %}\r\n### Installs from\r\nurl --url http:\/\/ks.domain.com\/redhat\/9AS\/os\r\n{% endblock %}\r\n\r\n### Sets the language to use during installation and the default language to use on the installed system.\r\nlang en_US.UTF-8\r\n\r\n### Sets the default keyboard type for the system.\r\nkeyboard --vckeymap={{ keyboard|default('us')  }} --xlayouts={{ keyboard|default('us')  }}\r\n\r\n### Sets the system time zone.\r\n{% if ntpservers %}\r\n{% for ntpserver in ntpservers|split(',') %}\r\ntimesource --ntp-server={{ ntpserver }}\r\n{% endfor %}\r\n{% else %}\r\ntimesource --ntp-server=0.pool.ntp.org\r\ntimesource --ntp-server=1.pool.ntp.org\r\n{% endif %}\r\ntimezone Europe\/Zurich --utc\r\n\r\n{% block network %}\r\n{% if bond_iface_name and bond_members and bond_mode and ip and netmask and gateway and nameservers %}\r\nnetwork --noipv6 --bootproto=static --ip={{ getVariable('ip') }} --netmask={{ getVariable('netmask') }} --gateway={{ getVariable('gateway') }} --nameserver={{ nameservers|replace({\"\\n\": \"\", \"\\r\": \",\", \" \": \",\"}) }} --device={{ getVariable('bond_iface_name') }} --bondslaves={{ bond_members|replace({\"\\n\": \"\", \"\\r\": \",\", \" \": \",\"}) }} --bondopts=mode={{ getVariable('bond_mode') }} --hostname={{ getServerInfo('name') }} --activate\r\n{% for member in bond_members|split(',') %}\r\nnetwork --noipv6 --noipv4 --device={{ member }} --onboot=no --no-activate\r\n{% endfor %}\r\n{% elseif ip and netmask and gateway and nameservers %}\r\nnetwork --noipv6 --bootproto=static --ip={{ getVariable('ip') }} --netmask={{ getVariable('netmask') }} --gateway={{ getVariable('gateway') }} --nameserver={{ nameservers|replace({\"\\n\": \"\", \"\\r\": \",\", \" \": \",\"}) }} --hostname={{ getServerInfo('name') }} --device={{ getServerInfo('mac') }} --bindto=mac\r\n{% else %}\r\nnetwork --bootproto=dhcp --hostname={{ getServerInfo('name') }}\r\n{% endif %}\r\n{% endblock %}\r\n\r\n### Root password (Default is: admin)\r\nrootpw --iscrypted {{ root_password|default('$6$OpP07KPb4vK1q7RT$FEhgJKEIlVH2oKaIFhAqs9HOFslGfKqs1DSTrLgHaJ.BWruYgDAAkFZDXcZNn06c6zj3Yq5NXmS4Lqckd5y.8\/') }}\r\n\r\n### Do not configure X on the installed system.\r\nskipx\r\n\r\n{% block firewall %}\r\n### Configure firewall settings for the system.\r\n### --enabled reject incoming connections that are not in response to outbound requests\r\n### --ssh   allow sshd service through the firewall\r\nfirewall --enabled --service=ssh\r\n{% endblock %}\r\n\r\n{% block authselect %}\r\n### Sets up the authentication options for the system.\r\n### The SSDD profile sets sha512 to hash passwords. Passwords are shadowed by default\r\n### See the manual page for authselect-profile for a complete list of possible options.\r\nauthselect --enableshadow --passalgo=sha512 --kickstart select sssd\r\n{% endblock %}\r\n\r\n{% block selinux %}\r\n{% if selinux == \"Yes\" %}\r\nselinux --enforcing\r\n{% else %}\r\nselinux --disabled\r\n{% endif %}\r\n{% endblock %}\r\n\r\n{% block partition %}\r\n### Sets how the boot loader should be installed.\r\n{% if install_disk %}\r\nbootloader --location=mbr --boot-drive={{install_disk}} --append=\"nofb quiet splash=quiet\" \r\n{% else %}\r\nbootloader --location=mbr --boot-drive=sda --append=\"nofb quiet splash=quiet\" \r\n{% endif %}\r\n\r\n### Initialize any invalid partition tables found on disks.\r\nzerombr\r\n\r\n### Removes partitions from the system, prior to creation of new partitions.\r\n### By default, no partitions are removed.\r\n### --linux erases all Linux partitions.\r\n### --initlabel Initializes a disk (or disks) by creating a default disk label for all disks in their respective architecture.\r\n{% if install_disk %}\r\nclearpart --all --initlabel --drives={{install_disk}}\r\nignoredisk --only-use={{install_disk}}\r\n{% else %}\r\nclearpart --all --initlabel --drives=sda\r\n{% endif %}\r\n\r\n### Create primary system partitions.\r\n\r\n# \/!\\ This partitioning require a disk size that has at least 80Gb \/!\\\r\n\r\npart \/boot --fstype xfs --size=1024 --label=BOOTFS\r\npart \/boot\/efi --fstype vfat --size=1024 --label=EFIFS\r\npart pv.01 --size=100 --grow\r\n\r\n### Create logical volumes\r\nvolgroup rhel --pesize=4096 pv.01\r\n\r\nlogvol swap --fstype swap --name=lv_swap --vgname=rhel --size=4096 --label=SWAPFS\r\nlogvol \/ --fstype xfs --name=lv_root --vgname=rhel --size=12288 --label=ROOTFS\r\nlogvol \/home --fstype xfs --name=lv_home --vgname=rhel --size=4096 --label=HOMEFS --fsoptions=\"nodev,nosuid\"\r\nlogvol \/opt --fstype xfs --name=lv_opt --vgname=rhel --size=8192 --label=OPTFS --fsoptions=\"nodev\"\r\nlogvol \/tmp --fstype xfs --name=lv_tmp --vgname=rhel --size=10240 --label=TMPFS --fsoptions=\"nodev,noexec,nosuid\"\r\nlogvol \/var\/log --fstype xfs --name=lv_log --vgname=rhel --size=10240 --label=LOGFS --fsoptions=\"nodev,noexec,nosuid\"\r\nlogvol \/var\/log\/audit --fstype xfs --name=lv_audit --vgname=rhel --size=4096 --label=AUDITFS --fsoptions=\"nodev,noexec,nosuid\"\r\nlogvol \/var --fstype xfs --name=lv_var --vgname=rhel --size=20480 --label=VARFS --fsoptions=\"nodev\"\r\n{% endblock %}\r\n\r\n{% block systempackages %}\r\n%packages --ignoremissing --excludedocs\r\n@core\r\n@^minimal-environment\r\niotop\r\nnfs-utils\r\nsetroubleshoot\r\nsystem-storage-manager\r\ntraceroute\r\ntelnet\r\nnet-tools\r\nkexec-tools\r\nchrony\r\nperl\r\nwget\r\ncurl\r\ncloud-init\r\nvim\r\n%end\r\n{% endblock %}\r\n\r\n{% block syspurpose %}\r\n{% if rhel_subscription_org and rhel_subscription_key %}\r\n### System Purpose\r\nsyspurpose --role=\"Red Hat Enterprise Linux Server\"\r\nsyspurpose --sla=\"Standard\"\r\nsyspurpose --usage=\"Production\"\r\n{% endif %}\r\n{% endblock %}\r\n\r\n%pre-install\r\nwget -qO \/dev\/null \"{{ getLogUrl('info', 'Started \"PRE-INSTALL\"') }}\"\r\n%end\r\n\r\n%post --log=\/root\/post-install.log\r\n\r\necho \"Start post installation process\"\r\nwget -qO \/dev\/null \"{{ getLogUrl('info', 'Started \"POST\"') }}\"\r\n\r\n# Sync time\r\necho \"Updating system time\"\r\nchronyc makestep\r\nhwclock --systohc\r\n\r\n{% block subscriptionmanager %}\r\necho \"Subscribing to RHEL\"\r\n{% if rhel_subscription_org and rhel_subscription_key %}\r\nsubscription-manager register --org={{ rhel_subscription_org }} --activationkey={{ rhel_subscription_key }}\r\nsubscription-manager repos --enable codeready-builder-for-rhel-9-x86_64-rpms\r\n{% endif %}\r\n{% endblock %}\r\n\r\n{% block epelrepo %}\r\necho \"Install epel repo\"\r\ndnf install -y https:\/\/dl.fedoraproject.org\/pub\/epel\/epel-release-latest-9.noarch.rpm\r\n{% endblock %}\r\n\r\n{% block cloudinit %}\r\necho \"Get cloud-init config\"\r\nwget -qO \/etc\/cloud\/cloud.cfg.d\/10_post-install.cfg -Y off {{ getPostInstallURL() }}\r\n{% endblock %}\r\n\r\n{% block packages %}\r\n{% if packages %}\r\necho \"Install additional packages\"\r\ndnf -y install {{ packages|replace({\"\\n\": \"\", \"\\r\": \" \"}) }}\r\n{% endif %}\r\ndnf makecache\r\ndnf -y update\r\n{% endblock %}\r\n\r\n{% block aliases %}\r\n{% if emailadmin %}\r\necho \"Set email admin alias\"\r\ncat <<EOF >>\/etc\/aliases\r\nroot:           {{ emailadmin }}\r\nEOF\r\nnewaliases\r\n{% endif %}\r\n{% endblock %}\r\n\r\n{% block ndns %}\r\necho \"Disable auto-update of \/etc\/resolv.conf by NetworManager\"\r\necho -e \"[main]\\ndns=none\" > \/etc\/NetworkManager\/conf.d\/99-local.conf\r\n{% endblock %}\r\n\r\n{% block resolvconf %}\r\necho \"Set default domain\"\r\necho \"search {{ domain|default('domain.com')}}\" >> \/etc\/resolv.conf\r\n{% endblock %}\r\n\r\n{% block hosts %}\r\n{% if ip and domain %}\r\necho \"Set {{ getServerInfo('name') }}.{{ domain }} to \/etc\/hosts\"\r\necho \"{{ ip }} {{ getServerInfo('name') }}.{{ domain }} {{ getServerInfo('name') }}\" >> \/etc\/hosts\r\n{% endif%}\r\n{% endblock %}\r\n\r\n{% block authorizedkeys %}\r\necho \"Configure SSH authorized_keys\"\r\n{% if remote_ssh_user and remote_ssh_keys %}\r\nuser_exists=false\r\ngetent passwd {{ remote_ssh_user }} >\/dev\/null 2>&1 && user_exists=true\r\n\r\n{%  if ssh_user != 'root' %}\r\n{% set home_dir=\"\/home\" %}\r\nif ! $user_exists; then\r\nuseradd -m {{ remote_ssh_user }} && user_exists=true\r\nfi\r\n{% endif %}\r\n\r\nif $user_exists; then\r\nmkdir -p \"{{home_dir}}\/{{ remote_ssh_user }}\/.ssh\"\r\ncat << EOF >> {{home_dir}}\/{{ remote_ssh_user }}\/.ssh\/authorized_keys\r\n{{ remote_ssh_keys }}\r\nEOF\r\nchmod 0700 \"{{home_dir}}\/{{ remote_ssh_user }}\/.ssh\"\r\nchmod 0600 \"{{home_dir}}\/{{ remote_ssh_user }}\/.ssh\/authorized_keys\"\r\nchown -R \"{{ remote_ssh_user }}\" \"{{home_dir}}\/{{ remote_ssh_user }}\/.ssh\"\r\n{% if selinux == \"Yes\" %}\r\ncommand -v restorecon && restorecon -RvF \"{{home_dir}}\/{{ remote_ssh_user }}\/.ssh\" || true\r\n{% endif %}\r\n{%  if ssh_user != 'root' %}\r\ncat << EOF > \/etc\/sudoers.d\/20_{{ remote_ssh_user }}\r\n{{ remote_ssh_user }} ALL = (root) NOPASSWD : ALL\r\nDefaults:{{ remote_ssh_user }} !requiretty\r\nEOF\r\n{% endif %}\r\nfi\r\n{% endif %}\r\n{% endblock %}\r\n\r\n{% block puppet %}\r\n{% if puppet == \"Yes\" %}\r\necho \"Installing puppet agent\"\r\ncurl -k https:\/\/puppet.domain.com\/packages\/current\/install.bash | \/usr\/bin\/sudo bash -s main:server=puppet.domain.com agent:certname={{ getServerInfo('name') }} agent:environment=production\r\n{% endif %}\r\n{% endblock %}\r\n\r\n{% block selinuxautorelabel %}\r\n{% if selinux == \"Yes\" %}\r\necho \"Enforce complete relabel\"\r\nselinuxenabled && \/bin\/touch \/.autorelabel\r\n{% endif %}\r\n{% endblock %}\r\n\r\n# Enable locate database\r\n\/usr\/bin\/systemctl enable mlocate-updatedb.timer\r\n\/usr\/bin\/systemctl start mlocate-updatedb.timer\r\n\r\necho \"Build done!\"\r\nwget -qO \/dev\/null \"{{ getLogUrl('info', 'Ended \"POST\"') }}\"\r\n\r\n# Disable host provisioning after installation\r\necho \"Disabling {{ getServerInfo('name') }} in host provisioning server\"\r\nwget -Y off -qO \/dev\/null {{ getServiceURL() }}\/disable\r\n\r\nsync\r\ngrub2-mkconfig\r\n%end\r\n\r\n### Reboot after the installation is complete.\r\nreboot","postinstall":"{% block cloudinit %}\r\n### This yaml formated config file handles cloud-init config\r\ndisable_ec2_metadata: false\r\ndatasource_list: [ \"ConfigDrive\", \"None\"]\r\ndatasource:\r\n  None:\r\n    userdata_raw: |\r\n      #!\/bin\/bash\r\n      touch \/etc\/cloud\/cloud-init.disabled\r\n      touch \/var\/run\/reboot-required\r\n      rm -f \/etc\/cloud\/cloud.cfg.d\/10_post-install.cfg\r\n{% if remove_install_logs == \"Yes\" %}\r\n      rm -f \/root\/original-ks.cfg\r\n      rm -f \/root\/anaconda-ks.cfg\r\n      rm -f \/root\/post-install.log\r\n{% endif %}\r\n    metadata:\r\n      instance-id: {{ getServerInfo('name') }}\r\n      local-hostname: {{ getServerInfo('name') }}\r\n\r\nnetwork:\r\n  config: disabled\r\n\r\n{% endblock %}","available":true}
```