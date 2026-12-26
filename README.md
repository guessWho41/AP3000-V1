# AP3000-V1
Cudy AP3000 (AP3000-V1) custom build with LuCi.
Repository for building custom [OpenWrt](https://github.com/openwrt/openwrt) for Cudy AP3000 (AP3000-V1) based on [Pesa1234's](https://forum.openwrt.org/u/pesa1234) [GL.iNET - MT 6000 custom build](https://github.com/pesa1234/MT6000_cust_build) and [Cjom's](https://forum.openwrt.org/u/cjom) [GL-MT6000 custom OpenWrt firmware builder](https://github.com/cjom/gl-mt6000) with following customisations:

<!-- package-list-start -->
- [Pesa1234's](https://forum.openwrt.org/u/pesa1234) [patches](https://github.com/pesa1234/openwrt)
- [smp_affinity](https://github.com/guessWho41/AP3000-V1/blob/main/files/etc/init.d/smp_affinity) script to spread network interrupts and receive processing across all CPUs
- Dropbear replaced with OpenSSH and SFTP with [hardened config](https://github.com/cjom/GL-MT6000/tree/main/files/etc/ssh) by [Cjom](https://forum.openwrt.org/u/cjom)
- Mbed TLS relaced with OpenSSL
- Wi-Fi UCODE scripts
- bridger
- TCP BBR
- usteer
- ZRAM
- Removed: dnsmasq, odhcp and ppp
<!-- package-list-end -->
