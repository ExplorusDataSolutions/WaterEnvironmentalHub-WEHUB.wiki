EngineY exists in its own [repository](https://github.com/tesera/EngineY). EngineY runs on Rails 2.3.5 and  Ruby 1.8.7.

## last updates
#### yr on Jan 31 2013
Second Rails security vulnerability in the last month (CVE-2013-0156 and CVE-2013-0333) . Upgraded publicly facing apps like search. Had some issues which I don't really recall and decided to make gemsets for each apps; search, catalogue and engineY. Also done these:

1. Reinstalled RVM and created gemset for each app.
2. Changed EngineY so can use bundler like other rails 3 apps: http://gembundler.com/rails23.html
3. made rvm wrapper for thin and removed the old boot.sh file. now thin is started like `` sudo service thin start ``


## To install EngineY

#### Setting up Ruby 1.8.7 ans Rails 2.3.5
1. cd into apps directory
2. cd WEHub
3. clone repo: `` git clone https://github.com/tesera/WEHub.git ``
4. install RVM : https://rvm.io/rvm/install/  `` \curl -L https://get.rvm.io | bash -s stable ``
5. install ruby 1.8.7 : `` rvm install 1.8.7 ``
6. switch to new ruby : `` rvm use 1.8.7 ``
7. create new gemset : `` rvm gemset create weenginey-rails235 ``
8. switch to new gemset: `` rvm 1.8.7@weenginey-rails235 ``
9. install rails 2.3.5 : `` gem install rails -v 2.3.5 ``
10. run bundler : `` bundle install ``
11. there should be a .rvmrc file in the app root it has to match the gemset created.

#### Creating RVM wrapper for thin web server (for RedHat other OS might be different)
from : http://stackoverflow.com/questions/3230404/rvm-and-thin-root-vs-local-user with some changes

1. create init.d entry for thin: `` rvmsudo thin install ``
2. I had to move rc.d file on RedHat : `` sudo mv /etc/rc.d/thin /etc/rc.d/init.d/thin `` from http://stackoverflow.com/questions/8198736/cant-configure-thin-to-start-at-system-boot-on-centos
3. register init.d script : `` sudo /sbin/chkconfig --level 345 thin on ``
4. generate boot config: `` sudo thin config -C /etc/thin/enginey.yml -c /var/rails/<apps dir> --servers 4 -e production ``
5. generate rvm wrapper : `` rvm wrapper 1.8.7@weenginey-rails235 bootup thin
6. edit thin init.d : `` sudo vi /etc/init.d/thin ``
7. change DEAMON var to: `` DAEMON=/usr/local/rvm/gems/ruby-<rubyversion>-<rubyrevision>@<gemset>/bin/thin ``
8. start service like: sudo service thin start

#### old documentation (depricated)
* Pull the code down
* Install RVM
* Setup rvm with Ruby 1.8.7 and Rails 2.3.5
* Run bundler
* Run EngineY's create.sh then populate.sh 
* Start Rails via _script/server -p 3002 --debugger_ to test that dependencies are resolved, then visit the running site to ensure it's working
* Stop the server
* Start the server using boot.sh to start the production environment



## Additional Environment Info

_rvm list_

>rvm rubies


>   ruby-1.9.2-p180 [ x86_64 ]

> => ruby-1.8.7-p334 [ x86_64 ]

_gem list --local_

> actionmailer (2.3.5)

> actionpack (2.3.5)

> activerecord (2.3.5)

> activeresource (2.3.5)

> activesupport (2.3.5)

> aws-s3 (0.6.2)

> builder (3.0.0)

> closure-compiler (1.0.0)

> columnize (0.3.6)

> daemons (1.1.4)

> disguise (2.0.0)

> eventmachine (0.12.10)

> hpricot (0.8.3)

> i18n (0.6.0)

> jammit (0.6.0)

> json (1.5.1)

> linecache (0.46)

> mail (2.4.4)

> mime-types (1.16)

> open4 (1.0.1)

> pg (0.10.0)

> Platform (0.4.0)

> polyglot (0.3.3)

> POpen4 (0.1.4)

> rack (1.0.1)

> rails (2.3.5)

> rake (0.8.7)

> rbx-require-relative (0.0.9)

> rmagick (2.13.1)

> ruby-debug (0.10.4)

> ruby-debug-base (0.10.4)

> ruby-openid (2.1.8)

> rubygems-update (1.3.7)

> thin (1.3.1)

> treetop (1.4.10)

> xml-simple (1.0.14)

> yui-compressor (0.9.3)