Welcome to the erl_flightmare wiki!

See original repository https://github.com/uzh-rpg/flightmare for official updates and documentation. 

for use on Ubuntu22.04, we need to build the following package from source:

## zmqpp
https://github.com/zeromq/zmqpp

### Install prerequisites
```bash
sudo apt install libsodium-dev libzmq3-dev
```
### clone zmqpp
```bash
git clone https://github.com/zeromq/zmqpp
```
### build according to install instructions from zmqpp
```bash
cd zmqpp
make
make check
sudo make install
make installcheck
```

# opencv install
pip install "opencv-python==4.5.5.64"
