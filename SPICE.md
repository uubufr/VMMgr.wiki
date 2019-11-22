## SPICE

Note: Some default vars are in VMMgr_.conf


enable Spice with:

**SPICE=on**

Interface to use:

**SPICEIP=spice-bridge**

Type of interface. Can be: bridge or tun

**SPICETYPE=bridge**

Generate a new port based on port range ( SPICEMINPORT - SPICEMAXPORT ):

**SPICEPORT=new**

Finally choose Spice template, found in DATA/VMMgr_Spice: SPICECLEAR use not encryption and a password. SPICESECURE use TLS + Password. See below for certificates

**SPICETPL=SPICESECURE**

SPICEMODE specify the channels mode. For now this is for all channels and you can choose between 'plaintext' and 'tls'

**SPICEMODE=tls**

Password for spice:

**SPICEPWD="spicepwd"**

Spice IP Version ( 4 or 6 )

**SPICEIPVER=6**

Spice ports range:

**SPICEMINPORT=2000**

**SPICEMAXPORT=3000**