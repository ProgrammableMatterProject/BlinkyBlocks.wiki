## Install the custom application dedicated to flash the bootloader
Currently the upgrade is performed sequentially, when the process is reliable enough we will devise to switch to parallel programming from the bootloader to the application. The following tutorial specifies a serie of commands where in-between the group of blinky blocks **must not** be restarted, unless it is explicitly written.

When we want to send control commands from the CLI towards the BB we first proceed with the creation of the spanning tree, and resetting colors to rgb(0,0,0) as follows:

`./blinkyApploaderCLI -t -c 0`

Now we want to deploy an application whose only purpose is to upgrade the bootloader

`./blinkyApploaderCLI -p 2020-07-08-Bootloader-as-application-aligned.hex` [download file](https://services-stgi.pu-pm.univ-fcomte.fr/visiblesim/files/blinkyblocks/2020-07-08-Bootloader-as-application-aligned.hex)

All the BB should gradually turn to green (as if it was a progress bar)
When all of them are a 100% green, jump to the start address of the application in Flash memory with:

`./blinkyApploaderCLI -j 0x8010000`

All the BB should turn magenta when they are ready

_For a reminder of available commands please refer to [help](https://github.com/ProgrammableMatterProject/BlinkyBlocks/wiki/Installation-and-Programming-Blinky-Blocks-V2/#help)._

## Upgrade the bootloader from the application you uploaded
Now the BB are ready to receive the new bootloader, we upload the file

`./blinkyApploaderCLI -t -c 0`
`./blinkyApploaderCLI -p 2020-09-21-Bootloader.hex` [download file](https://services-stgi.pu-pm.univ-fcomte.fr/visiblesim/files/blinkyblocks/2020-09-21-Bootloader.hex)

## Rebooting the bootloader
When all the BB are a 100% green, cut the power and wait for all of them to switch off (including the white LED indicator from power supply blocks)
Switch power back on, all the BB should light up in yellow meaning they are started in the new bootloader.
