sysctl net.inet.ip.forwarding=1

/etc/rc.d/pf start

gateway_enable="YES"
pf_enable="YES"
pf_rules="/etc/pf.conf"

ext_if=em0
rede="{10.9.0.0/24}"

nat on $ext_if from $rede to any -> ($ext_if)