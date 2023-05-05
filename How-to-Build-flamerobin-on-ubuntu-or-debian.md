get the flamerobin dependencies

<code bash>sudo apt-get build-dep flamerobin</code>

recent versions needs wxwidgets 3.2 (bellow example with ubuntu jammy)
https://docs.codelite.org/wxWidgets/repo320/

<code bash>
sudo apt-key adv --fetch-keys http://repos.codelite.org/CodeLite.asc
sudo apt-add-repository 'deb http://repos.codelite.org/wx3.2/ubuntu/ jammy universe'
sudo apt-get update
sudo apt-get install build-essential git cmake firebird-dev libnotify-dev libwxgtk3.2unofficial-dev -y</code>

install git

<code bash>

git clone https://github.com/mariuz/flamerobin.git


cd flamerobin

mkdir build
cd build
cmake ..
sudo make install

</code>

start it with


<code bash>

/usr/local/bin/flamerobin  &

</code>

connect or create a new database in /var/lib/firebird/3.0/data/