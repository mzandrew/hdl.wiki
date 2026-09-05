install rpi os (legacy 32bit)

`sudo raspi-config` # enable i2c and ssh

`sudo apt install -y vim-gtk3 libsdl2-ttf-dev`

`pip3 install zmq adafruit-blinka` # no longer needed / obsolete?

`mkdir ~/build`

`cd ~/build`

`git clone https://github.com/mzandrew/bin`

`git clone https://github.com/mzandrew/hdl`

`~/build/bin/setup/as_you_like_it.openocd.sh` # takes a while

`cd ~/build/hdl/python; make`

add aliases to ~/.bashrc:

`alias fpga=""`
`alias fpga12=""`
`alias gui="cd ~/build/hdl/python; ./protodune_LBLS_readout.py"`
`alias gui12="cd ~/build/hdl/python; ./protodune_LBLS_readout.py 12"`

`. ~/.bashrc`

from build machine, rsync bit/bin files to ~/build/hdl/ise-projects/...

`fpga12; gui12` # for 12 channel version

`fpga; gui` # full 48 channel version

other:

-V1RAW = -5.1 V @ 1.7 A

+V2RAW = +5.3 V @ 2.0 A

+V3RAW = +5.1 V @ 2.5 A