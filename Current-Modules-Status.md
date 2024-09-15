Here you can find the status of the modules RE'ed in uOFW.
For now, only kd/ modules are listed although there has also been some work on Pre-IPL, IPL, Reboot, and Syscon and Kirk firmwares.
 
The boot order list of these modules can be found [here](https://github.com/uofw/uofw/wiki/Firmware-Boot-Process).

Size is calculated using approximatively the last instruction address which isn't an import.

### Complete modules

| Module | Size | Status | Test date | Test result |
| ------ | ---- | ------ | --------- | ----------- |
| audio.prx | 0x02DDC | Overall clean code, lacks some docs | 2024-05-25 | VSH sound output working, input untested |
| chnnlsv.prx | 0x017D8 | Overall clean code, missing some docs | ? | Working? (TBC) |
| clockgen.prx | 0x006D0 | Clean code, missing some docs | ? | Working? (TBC) |
| codec_*g.prx | 0x00C30 | Overall clean code, lacks documentation | ? | Working? (TBC) |
| ctrl.prx | 0x021A8 | Clean code, good docs | ? | Working except Dualshock 3 input? (TBC) |
| exceptionman.prx | 0x00C1C | Overall clean code, lacks docs | ? | VSH seems to work, but crashes when running game (TBC) |
| ge.prx | 0x05CC8 | Clean code, good docs | ? | Working? (TBC) |
| init.prx | 0x01B98 | Clean code, missing some docs | ? | Working? (TBC) |
| interruptman.prx | 0x032B0 | Overall clean code, lacks some docs | ? | Not working? (TBC) |
| iofilemgr.prx | 0x05DC4 | Overall clean code, lacks some docs | ? | Display freezes at some point? (TBC) |
| isofs.prx | 0x0684C | Some functions could be improved, lacks some docs | 2024-08-28 | Works in few tested games but not all, see [details](https://github.com/uofw/uofw/pull/129) |
| led.prx | 0x00B42 | Clean code, missing docs | ? | Working? (TBC) |
| libaac.prx | 0x01464 | Overall clean code, lacks docs | ? | Not runnable? (TBC) |
| libatrac3plus.prx | 0x03BA4 | Overall clean code, lacks docs | ? | Not working (no at3+ sound produced)? (TBC) |
| loadcore.prx | 0x07720 | Clean code, lacks some docs | ? | Crashes at boot? (TBC) |
| loadexec_*g.prx | 0x033FC | Overall clean code, lacks documentation | ? | Working? (TBC) |
| mcctrl.prx | 0x0112C | Cannot be compiled, dirty stuff, no docs | ? | ? |
| mediaman.prx | 0x00FA4 | Clean code, missing docs | ? | Working? (TBC) |
| me_wrapper.prx | 0x02268 | Clean code, missing docs | ? | Working? (TBC) |
| modulemgr.prx | 0x08768 | Clean code, lacks some docs | ? | Crashes at boot? (TBC) |
| syscon.prx | 0x044C8 | Clean code, missing docs | ? | Working? (TBC) |
| sysmem.prx | 0x11E78 | Overall clean code, lacks docs | ? | Untested, not loadable? (TBC) |
| systimer.prx | 0x0095C | Overall clean code, lacks documentation | ? | Working? (TBC) |
| usersystemlib.prx | 0x0091C | Overall clean code, lacks docs | ? | Randomly crashing when using the web browser? (TBC) |
| wlanfirm_*g.prx | 0x00074 | Basic but improvable code, missing some docs | ? | Working? (TBC)

### Modules with some existing unfinished code

| Module | Size | Status |
| ------ | ---- | ------ |
| amctrl.prx | 0x01ADC | WIP by Linblow (offline for now) |
| avcodec.prx | 0x042D8 | See src/kd/avcodec for existing code |
| chkreg.prx | 0x00808 | See https://github.com/uofw/uofw/pull/91
| dmacman.prx | 0x01C84 | See src/kd/dmacman for existing code |
| http_storage.prx | 0x0674 | See src/kd/http_storage for existing code | 
| idstorage.prx | 0x01B44 | See src/kd/idstorage for existing code |
| libparse_http.prx | 0x00760 | See https://github.com/uofw/uofw/pull/125
| lowio.prx | 0x0B1A0 | Some work exists here: https://github.com/John-K/uofw/tree/lowio
| memlmd_*g.prx | 0x01F00 | See src/kd/memlmd for existing code
| mesg_led_*g.prx | 0x08028 | See src/kd/mesg_led for existing code. WIP by Linblow
| mlnbridge_msapp.prx | 0x00524 | See src/kd/mlnbridge_msapp for existing code
| np_core.prx | 0x00A28 | See src/kd/np_core for existing code
| np_inst.prx | 0x00660 | See src/kd/np_inst for existing code
| openpsid.prx | 0x03518 | See src/kd/openpsid for existing code
| power_*g.prx | 0x05EE8 | Complete but needed some fixes, see https://github.com/uofw/uofw/pull/82
| psheet.prx | 0x023C4 | See src/kd/psheet for existing code. WIP by Linblow
| rtc.prx | 0x03C6C | See src/kd/rtc for existing code
| threadman.prx | 0x18688 | See src/kd/threadman for existing code
| usbacc.prx | 0x008A4 | See src/kd/usbacc for existing code

### Important orphan modules (subjectively from the most important to the least important)

* 0x00018688 threadman.prx (almost empty code existing in src/kd/threadman)
* 0x0000AE34 lfatfs.prx
* 0x00003CAC ata.prx
* 0x0000E420 umdman.prx
* 0x000071A8 umd9660.prx

### Orphan modules (smallest to biggest, pick the one you like and start reversing!)

* 0x000008A4 usbacc.prx
* 0x00000B1C audiocodec_260.prx
* 0x00000D70 pspnet_adhoc_discover.prx
* 0x00000DD4 g729.prx
* 0x00000DE0 videocodec_260.prx
* 0x00000E58 cert_loader.prx
* 0x0000105C vaudio.prx
* 0x00001188 lflash_fatfmt.prx
* 0x00001314 vshbridge_msapp.prx
* 0x000013EC irda.prx
* 0x000014E8 mpegbase_260.prx
* 0x00001598 usbmic.prx
* 0x0000162C iofilemgr_dnas.prx
* 0x000017BC usbstorboot.prx
* 0x00001F28 pspnet_adhoc_transfer_int.prx
* 0x00001F7C usbstor.prx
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
* 0x00002DF0 hpremote_*g.prx
* 0x00002E48 libupdown.prx
* 0x00002F38 mediasync.prx
* 0x00003030 umdcache.prx
* 0x0000314C codepage.prx
* 0x00003184 npdrm.prx
* 0x000031DC ifhandle.prx
* 0x0000328C np_auth.prx
* 0x000034C0 libdnas.prx
* 0x00003A10 usbpspcm.prx
* 0x00003B60 popsman.prx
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
* 0x000064A4 msaudio.prx
* 0x0000683C usbstormgr.prx
* 0x000069C0 registry.prx
* 0x0000726C libmp4.prx
* 0x0000744C pspnet_adhoc.prx
* 0x00007460 display_*g.prx
* 0x000078D0 mpeg.prx
* 0x00007D24 np9660.prx
* 0x00007EC4 libasfparser.prx
* 0x0000832C usbcam.prx
* 0x0000879C utility.prx
* 0x00008A1C pspnet_upnp.prx
* 0x00008E8C usb.prx
* 0x000091BC impose_*g.prx
* 0x000095F0 np_commerce2.prx
* 0x00009CD4 mgvideo.prx
* 0x0000A148 pspnet.prx
* 0x0000A180 mpeg_vsh.prx
* 0x0000B560 mgr.prx
* 0x0000C8D8 fatms.prx
* 0x0000E110 msstor.prx
* 0x0000F80C mlnbridge.prx
* 0x0000FBA4 np_service.prx
* 0x00010DFC pspnet_apctl.prx
* 0x00015400 np_commerce2_regcam.prx
* 0x000176C0 libhttp.prx
* 0x0001807C wlan.prx
* 0x00018608 np_commerce2_store.prx
* 0x00025268 mp4msv.prx
* 0x00026F18 libssl.prx
* 0x0002CC74 np_matching2.prx
* 0x00030150 pspnet_inet.prx
* 0x0003E0C8 pops_*g.prx