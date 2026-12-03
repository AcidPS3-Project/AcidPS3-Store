# AcidPS3 Store
AcidPS3 Store is NOT an official store replacement. This is the HOMEBREW STORE ONLY!!! There is no pirated content in this store.

IT DOES NOT TRIES TO REPLACE THE PlayStation STORE!!

Compatible with CFW and HEN.

# How to compile?
You need a machine running Linux. WSL is supported.

1. Get [PS3DEV](https://github.com/ps3dev/ps3dev) and it's dependencies.
2. Copy `/usr/local/ps3dev/portlibs/ppu/include/freetype2/freetype` folder to `/usr/local/ps3dev/portlibs/ppu/include` cuz idk why they don't fix it.
3. Install `nvidia-cg-toolkit` via `sudo apt-get install`, or whatever you use, `pacman -S`, idk.
4. Compile the homebrew using `make pkg` command.
5. Install PKG in your PS3 system.

# Additional Notes
* The homebrew's code is partially AI-Assisted.
* This project uses [cJSON](https://github.com/davegamble/cjson). License file can be found [here](CJSON_LICENSE).
* This project uses RSXUtil. The license for this utility is the same as the store's license.