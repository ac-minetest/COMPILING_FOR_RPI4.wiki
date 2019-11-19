COMPILING GAMES FOR RASPBERRY PI 4, raspbian OS

1. Minetest
  1. install dependencies
    `apt-get install build-essential cmake git libirrlicht-dev libbz2-dev libgettextpo-dev`
`libfreetype6-dev libpng12-dev libjpeg8-dev libxxf86vm-dev libgl1-mesa-dev libsqlite3-dev`
`libogg-dev libvorbis-dev libopenal-dev libhiredis-dev libcurl3-dev`

  2. download source files:
    `git clone https://github.com/minetest/minetest.git`
  3. download default minetest game files - go in /minetest/games and run
    `git clone https://github.com/minetest/minetest_game.git`
  4. create makefile for your system by running in /minetest folder:
    `cmake . -DENABLE_GETTEXT=1 -DENABLE_FREETYPE=1 -DENABLE_LEVELDB=1 -DENABLE_REDIS=1`
  5. compile using
    `make -j$(grep -c processor /proc/cpuinfo)`

  6. binary is now in /bin, run it with ./bin

----------------------------------------------------
2. Assault Cube 
1. check additional libraries installed
		`sudo apt-get install libsdl1.2debian libsdl-image1.2 zlib1g libogg0 libvorbis0a libopenal1`
2. clone Assault Cube repository to a folder called AC 
		`git clone https://github.com/assaultcube/AC.git`
3. change directory:
		`cd AC/source/src`
	change makefile compiler with:
		`sudo sed -i "s/clang++/g++/g" Makefile`
4. build and install
		`make install`
5. DONE. run with from AC folder with command 
	`./bin_unix/native_client --home=/home/pi/.assaultcube/v1.2next --init -t`

SCREENSHOT:
https://i.postimg.cc/8c7hKJYg/2019-11-19-154726-1280x720-scrot.png