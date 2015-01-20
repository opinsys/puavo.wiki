h2. Kernel-parameters

The following kernel-parameters are found to be useful with certain netboot devices. The are usually used to fix device specific problems or to add debug functionality.

| Kernel parameter                |	Device model      |	  Functionality                                               |
| --------------------------------|:---------------------:| -----------------------------------------------------------------:|
| crashkernel=128M                |    	                  | Activate Kdump-log on fat clients with atleast 2Gb ram.           |
| snd-hda-intel.position_fix=1	  | Epatec etc-2500	  | Fixes audio problems and makes pulseaudio stable.                 |
| acpi=force via-rhine.avoid_D3=1 | Epatec etc-3800	  | Fixes problems with shutdown and pxe boot after device reboot.    |
| reboot=b                        | Dell Optiplex 780     | Fixes the problem with software reboot                            |
| modprobe.blacklist=ath9k        | Zotac ID11 & ID12     | Inactivate internal wifi chip.                                    |