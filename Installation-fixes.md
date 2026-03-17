
## Cable drivers
After install Vivado might not be able to connect to the board - see [this issue](https://github.com/Zibrandtsen/AAPL-doc/issues/2). This is most likely because you forgot to install the cable drives after installation. They can be installed with
```sh
cd vivado_installation/Vivado/data/xicom/cable_drivers/lin64/install_script/install_drivers/
sudo ./install_drivers
```

Then relog or these commands might work for the drivers to take effect
```sh
sudo udevadm control --reload-rules
sudo udevadm trigger
```
