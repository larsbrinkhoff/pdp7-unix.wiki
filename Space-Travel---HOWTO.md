## How to run Space Travel

First you need to get the SIMH emulator with Graphic II support.

- `sudo apt-get install libsdl2-dev`
- `git clone https://github.com/larsbrinkhoff/simh/`
- `cd simh`
- `git checkout lars/graphics2`
- `make pdp7`
- `cd ..`

Second, get the PDP-7 Unix repository and build it.

- `sudo apt-get install libdatetime-perl`
- `git clone https://github.com/DoctorWkt/pdp7-unix`
- `cd pdp7-unix`
- `make`

Now start Unix, log in, and start Space Travel.

- `PATH=$PATH:$PWD/../simh/BIN make run`
- **login:** `ken`
- **password:** `ken`
- **@** `st`
