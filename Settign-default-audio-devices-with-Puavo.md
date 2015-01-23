Default audio devices can be set from the Puavo web interface. Before that required settings can be found out using terminal.

List audio devices
`puavo-pulseaudio-list`

The wanted audio device can be picked from the second column of the output. This string can be placed for the device by editing it at Puavo web interface.

Default volume for the audio device can be set by adding it to the end of the string separated with a pipe symbol.

`alsa_card.pci-0000_00_1e.2|output:analog-surround-41|alsa_output.pci-0000_00_1e.2.analog-surround-41|90%`

