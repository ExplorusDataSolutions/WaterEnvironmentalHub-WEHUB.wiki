Nginx is the WEHub's reverse proxy. It needs to be downloaded and installed from source. The nginx version available through CentOS's package manager (yum) does not work.

## Compiling and Installing

Grab the dependency: _curl -c - -O ftp://ftp.csx.cam.ac.uk/pub/software/programming/pcre/pcre-8.21.tar.gz_

Grab the source: _curl -c - -O http://nginx.org/download/nginx-1.0.13.tar.gz_

Run: 

_./configure --prefix=/etc/nginx/ --sbin-path=/usr/sbin/nginx --pid-path=/tmp/nginx.pid --error-log-path=/tmp/nginx.error.log --http-log-path=/tmp/nginx.access.log --user=nginx --group=nginx --conf-path=/etc/nginx/nginx.conf --with-pcre=/tmp/pcre-8.21/_

_make_

_sudo make install_

For more details visit these links:
* http://wiki.nginx.org/RedHatNginxInitScript
* http://wiki.nginx.org/Install#Building_Nginx_From_Source

## Setup

Copy the [nginx.conf](https://github.com/tesera/WEHub/blob/master/nginx/nginx.conf) file to the /etc/nginx/ directory

Copy [../init.d/nginx](https://github.com/tesera/WEHub/blob/master/init.d/nginx) to the /etc/init.d/ directory

run _'apps/search/boot.sh'_

run _'services/catalogue/boot.sh'_

run _'service nginx start'_