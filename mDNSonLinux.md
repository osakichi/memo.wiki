### RHEL
dnf install avahi.aarch64

dnf install nss-mdns.aarch64

firewall-cmd --add-service=mdns --permanent
### Ubuntu
apt install avahi-daemon