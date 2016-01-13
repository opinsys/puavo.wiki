## Kernel-parameters

The following kernel-parameters are found to be useful with certain netboot devices or laptops. They are usually used to fix device specific problems or to add debug functionality.

Kernel parameters can be set via Puavo device settings to all device types except ``bootserver``.

| Kernel parameter                |	Device model      |	  Functionality                                               |
| --------------------------------|-----------------------| ------------------------------------------------------------------|
| ``crashkernel=128M``                |    	      *            | Activate kernel crash dumping over SSH to bootservers. Should only be used on netboot devices with 2GB+ RAM |
| ``snd-hda-intel.position_fix=1``	  | Epatec etc-2500	  | Fixes audio problems and makes pulseaudio stable.                 |
| ``acpi=force`` ``via-rhine.avoid_D3=1`` | Epatec etc-3800	  | Fixes problems with shutdown and pxe boot after device reboot.    |
| ``reboot=b``                        | Dell Optiplex 780     | Fixes the problem with software reboot                            |
| ``modprobe.blacklist=ath9k``        | Zotac ID11 & ID12     | Inactivate internal wifi chip.                                    |
| ``modprobe.blacklist=r8169`` | (some devices) | Do not use the r8169 (wired network driver) module, use r8168 instead (r8168 is normally blacklisted). |



## Device Tags

Tags can be set via Puavo device settings to all device types other than boot servers. You can also set tags to all the devices under one school by editing the school settings.

| Tag                                          | Functionality |
|----------------------------------------------|----------------|
| ``noaccel``                                  | Disables graphics card 2D acceleration. Meant to be used with Epatec etc-3800 thin client that have stability issues with e.g. Wine (Windows applications). |
| ``txpower:VALUE``                            | ``VALUE ∊ {0..20}``. Set WiFi base station transmit power (dBm) for **all** frequencies.  |
| ``txpower5:VALUE``                           | ``VALUE ∊ {0..20}``. Set WiFi base station transmit power (dBm) for 5GHz frequencies.     |
| ``autopilot:MODE:USERNAME:PASSWORD``         | ``MODE  ∊ {stress, smoke}``. Set device to login automatically with a specified user account into a given test mode. |
| ``imagedownload-rate-limit:[0-9]+k``         | Set the device image download rate (rdiff-file) when updating the system versio on a laptop or a WiFi Base Station. Example: ``imagedownload-rate-limit:5000k`` 5000kbytes/s |
| ``enable_webmenu_feedback``                  | Activate feedback form to the Log out screen on desktop  |
| ``metacity_compositing``                     | Activate Metacity compositing (Enables transparency on e.g. Open Sankore)  |
| ``disable-acpi-wakeup``                      | Turn of Acpi wakeups (fixes issues such as computer turning on randomly e.g. HP Elitebook 820)  |
| ``no-disable-acpi-wakeup``                   | Opposite behaviour to the ``no-disable-acpi-wakeup`` tag | 
| ``intel-backlight``                          | käyttää X:n jotain erillistä tapaa säätää taustavalon kirkkautta, jos acpin kautta toimiva normitapa ei toimi huonon acpin takia  |
| ``no-intel-backlight``                       | | 
| ``use_sharedir_mounts``                      | Mount homedir and shared folders from the boot server to the laptop. |
| ``no_sharedir_mounts``                       | Do not mount homedir and shared folders from the bootserver to the laptop. |
| ``no_use_remotemounts``                      | Do not mount homedir and shared folders from the bootserver to the laptop. Only in images after 29.1.2015 |
| ``use_remotemounts``                         | Mount homedir and shared folders from the boot server to the laptop. Even if ``no_use_remotemounts`` is defined, only in images after 29.1.2015 | 
| ``greeter_background_mode:random``           | Set random login screen wallpaper from the folder ``/usr/share/backgrounds/puavo-greeter`` |
| ``greeter_background_mode:dynamic``          | Set dynamic login screen wallpaper defined by the tag greeter_background |
| ``greeter_background:FILEPATH``              | Set path to wallpaper image file (inside the folder ``/usr/share/backgrouds/puavo-greeter``) |
| ``greeter_background_firstlogin:FILEPATH``   | Set path to wallpaper image file (inside the folder ``/usr/share/backgrouds/puavo-greeter``), but this is effective only when no logins have been done on this host (overrides ``greeter_background`` on first login). ((In some old versions this tag was named ``greeter_firstlogin_background:FILEPATH``, this is deprecated.)). |
| ``greeter_background_random_subdir:DIRPATH`` | Set path to the folder with wallpaper images to be shown randomly. ``DIRPATH`` is a path under the folder ``/usr/share/backgrounds/puavo-greeter``.  |
| ``desktop_background:FILEPATH``              | Set path to default desktop wallpaper image file (inside the folder ``/usr/share/backgrounds``) |
| ``force_puavo_xrandr``                       | Forces the xrandr display settings set to the specific device. This will prevent ``gnome-settings-daemon`` from operation.   |
| ``no_force_puavo_xrandr``                    | Opposite behaviour to the tag ``force_puavo_xrandr``. |
| ``jetpipe``                                  | Enables activating jetpipe on all the device types (normally this is active only on fat clients and thin clients) |
| ``infotv``                                   | Device boots as a digital signage screen |
| ``enable_compiz``                            | Use Compiz as the window manager. |
| ``disable_compiz``                           | Use the default window manager. Has precedence over ``enable_compiz``. |
| ``enable_all_xsessions``                     | Enable selecting xsession via lightdm. |
| ``default_xsession:NAME``                    | Set the default xsession to ``NAME``, which must be the basename of one of the ``.desktop`` files in ``/usr/share/xsessions`` directory. |
| ``nosuspend``                                | Do not allow suspending a device, no matter what. |
| ``no_nosuspend``                             | Revert the effect of ``no_suspend``. |
| ``nolidsuspend``                             | Do not suspend when laptop lid closes.  User can not override this setting. |
| ``no_nolidsuspend``                          | Revert the effect of ``nolidsuspend``. |
| ``smartboard``                               | Use smartboard software on this host (use smartboard license). |
| ``no_smartboard``                            | Revert the effect of ``smartboard``. |
| ``remove_rt2800usb_at_shutdown``             | Remove ``rt2800usb``-kernel module at shutdown time (workarounds some kernel bugs). |
| ``no_remove_rt2800usb_at_shutdown``          | Revert the effect of ``remove_rt2800usb_at_shutdown``. |
| ``noremoteassistanceapplet``                 | Do not run ``puavo-remote-assistance-applet``. |
| ``no_noremoteassistanceapplet``              | Revert the effect of ``noremoteassistanceapplet``. |
| ``nokeyboard``                               | Activate functionality so that device can be used without a keyboard (show virtual keyboard, maybe other things). |
| ``no_nokeyboard``                            | Revert the effect of ``nokeyboard``. |
| ``no-wifi-powersave``                        | Disables power save for wifi interfaces. |
| ``edgers_mesa_dri``                          | Use some mesa-dri-packages from xorg-edgers. |
| ``no_edgers_mesa_dri``                       | Revert the effect of ``edgers_mesa_dri``. |
| ``trusty_xorg_drivers``                      | Use the default Ubuntu Trusty Xorg-drivers. |
| ``no_trusty_xorg_drivers``                   | Revert the effect of ``trusty_xorg_drivers``. |
| ``no_blacklist_yenta_socket``                | Do not blacklist "yenta_socket"-module. |
| ``no_no_blacklist_yenta_socket``             | Revert the effect of ``no_blacklist_yenta_socket``. |
| ``keep_system_service:SERVICE_NAME``         | Do not remove system SERVICE_NAME by default. |
| ``rm_session_service:SERVICE_NAME``          | Remove desktop session service SERVICE_NAME. |
| ``rm_system_service:SERVICE_NAME``           | Remove system service SERVICE_NAME. |
| ``force_release_keys:KEYLIST``               | Tell the kernel to force release of some keys on a keyboard.  KEYLIST is a comma-separated list of keys.  An example to fix some Lenovo Thinkpad volume keys: ``force_release_keys:a0,ae,b0`` |
| ``dconf_scaling_factor:NUM``                 | Set dconf-scaling-factor to NUM, where NUM is typically 0 or 1, but might be some other non-negative integer. |
| ``hitachicalib:NUM1:NUM2:NUM3:NUM4``         | Set xinput_calibrator values for Hitachi Projectors. |
