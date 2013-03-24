Here is the modules list sorted by size. This should help you to pick one to work on it, or to see the project's status.

For a more up-to-date info on modules being worked on, see the [repo's branches](https://github.com/uofw/uofw/branches).

Size is calculated using approximatively the last instruction address which isn't an import.

### Confirmed working modules

* 0x000044C8 syscon.prx
* 0x000021A8 ctrl.prx
* 0x00000B24 led.prx
* 0x0000095C systimer.prx

### Running modules with no issues detected, as far as the modules were tested

* 0x00002268 me_wrapper.prx
* 0x00000C30 codec_01g.prx

### Running modules with issues

* 0x0000091C usersystemlib.prx - randomly crashing when using the web browser.

### Modules not working at all (crashing during boot or entirely unfunctional)

* 0x00005DC4 iofilemgr.prx
* 0x00005CC8 ge.prx
* 0x000032B0 interruptman.prx
* 0x00002DDC audio.prx - freezes as soon as a sound is played
* 0x00000C1C exceptionman.prx

### Modules being worked on

* 0x00005EE8 power_01g.prx
* 0x000023C4 psheet.prx
* 0x00001F00 memlmd_01g.prx
* 0x00001464 libaac.prx
* 0x000006D0 clockgen.prx

### Orphan modules (smallest to biggest, pick the one you like and start reversing!)

* 0x00000060 wlanfirm_01g.prx
* 0x00000074 wlanfirm_02g.prx
* 0x00000074 wlanfirm_03g.prx
* 0x00000074 wlanfirm_04g.prx
* 0x00000074 wlanfirm_07g.prx
* 0x00000074 wlanfirm_09g.prx
* 0x00000524 mlnbridge_msapp.prx
* 0x00000660 np_inst.prx
* 0x00000674 http_storage.prx
* 0x00000760 libparse_http.prx
* 0x00000808 chkreg.prx
* 0x000008A4 usbacc.prx
* 0x00000A28 np_core.prx
* 0x00000B1C audiocodec_260.prx
* 0x00000C48 codec_04g.prx
* 0x00000C48 codec_07g.prx
* 0x00000C48 codec_09g.prx
* 0x00000C9C codec_11g.prx
* 0x00000D70 pspnet_adhoc_discover.prx
* 0x00000D8C codec_02g.prx
* 0x00000D8C codec_03g.prx
* 0x00000DD4 g729.prx
* 0x00000DE0 videocodec_260.prx
* 0x00000E58 cert_loader.prx
* 0x00000FA4 mediaman.prx
* 0x0000105C vaudio.prx
* 0x0000112C mcctrl.prx
* 0x00001188 lflash_fatfmt.prx
* 0x00001314 vshbridge_msapp.prx
* 0x000013EC irda.prx
* 0x000014E8 mpegbase_260.prx
* 0x00001598 usbmic.prx
* 0x0000162C iofilemgr_dnas.prx
* 0x000017BC usbstorboot.prx
* 0x000017D8 chnnlsv.prx
* 0x00001ADC amctrl.prx
* 0x00001B44 idstorage.prx
* 0x00001B98 init.prx
* 0x00001C84 dmacman.prx
* 0x00001F28 pspnet_adhoc_transfer_int.prx
* 0x00001F7C usbstor.prx
* 0x00001FC0 memlmd_02g.prx
* 0x00001FC0 memlmd_03g.prx
* 0x00001FC0 memlmd_04g.prx
* 0x00001FC0 memlmd_07g.prx
* 0x00001FC0 memlmd_09g.prx
* 0x00001FC0 memlmd_11g.prx
* 0x00001FD0 hpremote_01g.prx
* 0x000021D0 hpremote_11g.prx
* 0x000022FC sircs.prx
* 0x000023FC np_campaign.prx
* 0x00002480 pspnet_wispr.prx
* 0x000025EC libparse_uri.prx
* 0x00002790 libaudiocodec2.prx
* 0x00002798 pspnet_resolver.prx
* 0x0000289C libmp3.prx
* 0x00002A70 sc_sascore.prx
* 0x00002A94 libdnas_core.prx
* 0x00002BF0 memab.prx
* 0x00002C9C libgameupdate.prx
* 0x00002DBC hpremote_02g.prx
* 0x00002DF0 hpremote_03g.prx
* 0x00002DF0 hpremote_04g.prx
* 0x00002DF0 hpremote_07g.prx
* 0x00002DF0 hpremote_09g.prx
* 0x00002E48 libupdown.prx
* 0x00002F38 mediasync.prx
* 0x00003030 umdcache.prx
* 0x00003074 display_01g.prx
* 0x0000314C codepage.prx
* 0x00003184 npdrm.prx
* 0x000031DC ifhandle.prx
* 0x0000328C np_auth.prx
* 0x0000332C display_11g.prx
* 0x000033FC loadexec_01g.prx
* 0x000033FC loadexec_02g.prx
* 0x000033FC loadexec_03g.prx
* 0x000033FC loadexec_04g.prx
* 0x000033FC loadexec_07g.prx
* 0x000033FC loadexec_09g.prx
* 0x000033FC loadexec_11g.prx
* 0x000034C0 libdnas.prx
* 0x00003518 openpsid.prx
* 0x00003A10 usbpspcm.prx
* 0x00003B60 popsman.prx
* 0x00003BA4 libatrac3plus.prx
* 0x00003C6C rtc.prx
* 0x00003CAC ata.prx
* 0x00003DCC pspnet_adhoc_download.prx
* 0x000040D0 usbdmb.prx
* 0x000041C0 pspnet_adhoc_auth.prx
* 0x000042D8 avcodec.prx
* 0x00004514 usb1seg.prx
* 0x000045B8 pspnet_adhoc_matching.prx
* 0x00004784 np.prx
* 0x00004E90 usbstorms.prx
* 0x00004FA4 usbgps.prx
* 0x000053B4 vshbridge.prx
* 0x00005850 semawm.prx
* 0x00005CB0 pspnet_adhocctl.prx
* 0x00005DB0 display_02g.prx
* 0x00005EE8 power_02g.prx
* 0x00005EE8 power_03g.prx
* 0x00005EE8 power_04g.prx
* 0x00005EE8 power_07g.prx
* 0x00005EE8 power_09g.prx
* 0x00005EE8 power_11g.prx
* 0x000064A4 msaudio.prx
* 0x0000674C display_07g.prx
* 0x0000683C usbstormgr.prx
* 0x0000684C isofs.prx
* 0x000069C0 registry.prx
* 0x00006BC8 mesg_led_01g.prx
* 0x000071A8 umd9660.prx
* 0x0000726C libmp4.prx
* 0x00007310 display_03g.prx
* 0x0000744C pspnet_adhoc.prx
* 0x00007460 display_04g.prx
* 0x00007460 display_09g.prx
* 0x00007658 mesg_led_02g.prx
* 0x00007720 loadcore.prx
* 0x000078D0 mpeg.prx
* 0x00007D24 np9660.prx
* 0x00007EC4 libasfparser.prx
* 0x00008028 mesg_led_03g.prx
* 0x00008028 mesg_led_04g.prx
* 0x00008028 mesg_led_07g.prx
* 0x00008028 mesg_led_09g.prx
* 0x00008028 mesg_led_11g.prx
* 0x0000832C usbcam.prx
* 0x00008768 modulemgr.prx
* 0x0000879C utility.prx
* 0x00008A1C pspnet_upnp.prx
* 0x00008E8C usb.prx
* 0x000091BC impose_01g.prx
* 0x000091BC impose_02g.prx
* 0x000091BC impose_03g.prx
* 0x000091BC impose_04g.prx
* 0x000091BC impose_07g.prx
* 0x000091BC impose_09g.prx
* 0x000091BC impose_11g.prx
* 0x000095F0 np_commerce2.prx
* 0x00009CD4 mgvideo.prx
* 0x0000A148 pspnet.prx
* 0x0000A180 mpeg_vsh.prx
* 0x0000AE34 lfatfs.prx
* 0x0000B1A0 lowio.prx
* 0x0000B560 mgr.prx
* 0x0000C8D8 fatms.prx
* 0x0000E110 msstor.prx
* 0x0000E420 umdman.prx
* 0x0000F80C mlnbridge.prx
* 0x0000FBA4 np_service.prx
* 0x00010DFC pspnet_apctl.prx
* 0x00011E78 sysmem.prx
* 0x00015400 np_commerce2_regcam.prx
* 0x000176C0 libhttp.prx
* 0x0001807C wlan.prx
* 0x00018608 np_commerce2_store.prx
* 0x00018688 threadman.prx
* 0x00025268 mp4msv.prx
* 0x00026F18 libssl.prx
* 0x0002CC74 np_matching2.prx
* 0x00030150 pspnet_inet.prx
* 0x0003CF98 pops_01g.prx
* 0x0003D010 pops_11g.prx
* 0x0003E03C pops_02g.prx
* 0x0003E03C pops_03g.prx
* 0x0003E0B0 pops_04g.prx
* 0x0003E0C8 pops_07g.prx
* 0x0003E0C8 pops_09g.prx