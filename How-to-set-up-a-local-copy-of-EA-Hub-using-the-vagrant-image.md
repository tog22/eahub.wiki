**Required software:**
* Install [Virtualbox](https://www.virtualbox.org/wiki/Downloads)
* Install [Virtualbox extensions](https://www.virtualbox.org/wiki/Downloads)
* Install [Vagrant](https://www.vagrantup.com/downloads.html)

**Download eahub vagrant box**  
From [here](https://drive.google.com/open?id=0B2NgGKdbGAHZRnFTOGpnbVE4dlE)  
This contains a **virtualbox image** of ubuntu server having lamp, drupal7 and eahub source pulled as of 10-Sep-15. it will not have the db data, you will have to download it separately.
Everything has been configured according to the instructions on [How to set up a local development copy]

**Vagrant setup**

Create a directory that will act as a shared folder between the VM and your host machine. Your vagrant ( config ) file will also be created in this directory.
eg:  
`mkdir eahub_dev`  

`cd eahub_dev`

**Add vagrant box**  
vagrant box add [assign-a-box-name] /path/to/the/new.box  
Eg:
`vagrant box add eahub ~/Downloads/dev_eahub.box`

**Initialize vagrant**  
`vagrant init [name-of-box-you-just-created]` - this will create the Vagrantfile

**Configure**  
Enable port forwarding to your vm uncomment `config.vm.network "forwarded_port", guest: 80, host: 8080` in your_path/eahub_dev/Vagrantfile. Edit the port number if you prefer to.

Add `127.0.0.1 local.effectivealtruismhub.com` to /etc/hosts on your host system (Not VM)

------

**Settings on the VM**

cd to path containing Vagrantfile

**Start the VM**  
`vagrant up`

**SSH into VM**  
`vagrant ssh`

**Download**  
eahub db from http://bit.ly/1KXRPLu  

**Import**
If you downloaded the database on your host machine, you'll need to move it to a directory that's shared between the host and virtual machines. By default, the directory that contains `Vagrantfile` on your host machine is linked to `/vagrant` on your virtual machine.

`mysql -u root -p eahub < /path/to/import_file.sq`  
default root password `SXxYNe;wOm)G`

**Configure**  
Edit `/home/vagrant/eahub/sites/effectivealtruismhub.com/settings.php` to reflect the forwarded port.
Change `$base_url = 'http://local.effectivealtruismhub.com'`  
to `$base_url = 'http://local.effectivealtruismhub.com:8080'`  
Change port number if configured differently on the Vagrantfile

Restart Apache server if necessary (`sudo service apache2 restart`).

----

Point browser to local.effectiveatruismhub.com:8080.

To shut down VM cd to Vagrantfile path and `vagrant halt`, start using `vagrant up`