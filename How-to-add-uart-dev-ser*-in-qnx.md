# Method
1. SSC_QUP_SE_1 can be used as uart 2 lines.

2. how to use uart driver, pls refer to the document: 80-PG469-39
and steps:
1:configure the trustzone
trustzone_images/core/settings/buses/qup_accesscontrol/qupv3/config/855/QUPAC_Access.c
const QUPv3_se_security_permissions_type qupv3_perms_auto[] =
{ QUPV3_SSC_SE1, QUPV3_PROTOCOL_UART_2W, QUPV3_MODE_FIFO, AC_HLOS, TRUE, TRUE, FALSE },
compile the tz and flash the devcfg

2: qnx side
For QUP_21:
just excute in the shell : devc-quipv3 -e -b115200 21 &
then the /dev/ser* will be generated

3. validate uart in qnx
stty baud=115200 bits=8 stopb=1 par=none -echo </dev/ser2
in32 0x268422C
out32 0x268422C 3
in32 0x268422C
cat /dev/ser2 &
echo sdf > /dev/ser2

# Test 
cat /dev/ser1 &                                           
[2] 1282119
echo sd > /dev/ser1
sd
[2] + Stopped (tty input)  cat /dev/ser1

# How to add in code

`target/hypervisor/host/startup.qvmhost.tmpl`
`===========================`
`diff --git a/target/hypervisor/host/startup.qvmhost.tmpl b/target/hypervisor/host/startup.qvmhost.tmpl`
`index 7f53a64b..ac7755da 100755`
`--- a/target/hypervisor/host/startup.qvmhost.tmpl`
`+++ b/target/hypervisor/host/startup.qvmhost.tmpl`
`@@ -25,6 +25,8 @@ then`
`fi`
`#endif`

`+on -ae devc-quipv3 -e -b115200 -lt 10 &`
`+`
`USB2_ENABLE=1`
`# Not assign ip address to ax0`
`export ASIX_IPADDR=`
`===========================`