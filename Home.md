##  Steps to setup your modem with aeris sim card. 

Activate your sim cards with the guide lines mentioned over [here](http://neo.aeris.com/support/get-started/get-started-overview/), and use the portal [here](http://ssaerport.aeris.com/web/guest/dashboard).

Once your sim card is active, you need to setup modem on raspberry pi or whichever device you are using. 
For pi with raspian OS, install network utilities used by the collector client to manage the cellular modem:

`$ sudo apt-get network-manager usb-modeswitch modemmanager wvdial`

do `lsusb` to see your modem attached 
it will show you the name, product id , and vendor id in the format like `19d2:2000`

Now,
`cd /tmp`

`tar -xzvf /usr/share/usb_modeswitch/configPack.tar.gz 19d2\:2000`

Now open the file 19d2:2000 and read the content of the file , copy similar kind of code shown below and paste it in /etc/usb_modeswitch.conf:

    `DefaultVendor=0x19d2`
    `DefaultProduct=0x2000`
    `TargetVendor=0x19d2`
    `TargetProduct=0x2002`
    `MessageContent="5553424312345678000000000000061e000000000000000000000000000000"`
    `MessageContent2="5553424312345679000000000000061b000000020000000000000000000000"`
    `MessageContent3="55534243123456702000000080000c85010101180101010101000000000000"`

After that you need to edit /etc/wvdial.conf file. 
Add the following content 
    [Dialer 3gconnect]

    Init1 = ATZ

    Init2 = ATQ0 V1 E1 S0=0 &C1 &D2 +FCLASS=0

    Init3 = AT+CGDCONT=1,"IP","internet"

    Stupid Mode = 1

    Modem Type = Analog Modem

    ISDN = 0

    Phone = *99#

    Modem = /dev/gsmmodem

    Username = { }

    Password = { }

    Baud = 460800

