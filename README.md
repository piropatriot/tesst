mv /etc/apt/sources.list.d/kali.sources /etc/apt/sources.list.d/kali.sources.bak

echo 'deb https://kali.download/kali kali-rolling main contrib non-free non-free-firmware' > /etc/apt/sources.list

echo 'Acquire::ForceIPv4 "true";' > /etc/apt/apt.conf.d/99force-ipv4

apt clean
apt update
