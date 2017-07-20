# As Admin

## BigSQL
I highly recommend the (cross-platform) installers from [BigSQL](https://www.openscg.com/bigsql/postgresql/installers.jsp/).
These include the [`Pretty Good Command Line Interface`](https://www.openscg.com/bigsql/package-manager/) which can make your life a LOT easier.

## EDB
The EDB [installers](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads) can also be handy, as they also include a GUI (stackbuilder) which makes installing extensions (like [PostGIS](http://postgis.net/)) easy.

## APT
Usual Linux apt workflow.

# As Not-Admin

## BigSQL (my prefered way to install)
Install the [`package manager`](https://www.openscg.com/bigsql/package-manager/) and follow the simple instructions. (Do not be afraid of what you may read on the linked site, there is **no need** to be `sudo` user or have `admin` privileges. 

## APT

I did not use this, but on linux, maybe you preffer it.
ForTrusty (14.04) from the official [website](https://www.postgresql.org/download/linux/ubuntu/) plus [PostGIS-Wiki](http://trac.osgeo.org/postgis/wiki/UsersWikiPostGIS23UbuntuPGSQL96Apt).
Create the file /etc/apt/sources.list.d/pgdg.list, and add a line for the repository:
```bash
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
Import the repository signing key, and update the package lists:
sudo apt-get install ca-certificates  # Wenn nicht vorhanden
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get install postgresql-9.6
sudo apt-get install postgresql-9.6-postgis-2.3 postgresql-contrib-9.6
```