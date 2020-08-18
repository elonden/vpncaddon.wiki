So how do I set this up.

In this example the VPN being used is OpenConnect being a Cisco compatible opensource variant.
OpenConnect is also VPNC compatible which means it can/will run the /etc/vpnc/vpnc-script by default and uses the variables and functions in that script.

The vpncaddon script is a precursor to the vpnc-script basically meaning we tell OpenConnect to use this script first and have the normal vpnc-script dotted over there.

Example of a startvpn script.

***
```
###############  
## Adding option to start VPN to corporate network


echo "Want to start a VPN session to Corporate ? (y/n) : " ; read -e -i y enablevpn

if [[ $enablevpn == y  ]]; then
echo " Whats the username ? : "
read -e -i administrator username

    eval `openconnect --authenticate --authgroup=<authgroup> -u $username <vpn access url>`;
    [ -n $COOKIE ] && echo $COOKIE |
     sudo openconnect -b --cookie-on-stdin $HOST --servercert $FINGERPRINT -s **/etc/vpnc/vpncaddon.sh**
fi

##############
```
***

The `<authgroup>` and `<vpn access url>` should be obtained via your network administrator.