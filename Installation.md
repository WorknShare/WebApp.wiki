## Prerequisites ##

* [Git](https://git-scm.com/)
* [VirtualBox](https://www.virtualbox.org/)
* [Vagrant](https://www.vagrantup.com/)
* [Cmder](http://cmder.net/) if you're using Windows. You'll probably need SSH public and private keys that you can generate with [Puttygen](https://www.ssh.com/ssh/putty/windows/puttygen).

## VM setup ##

Create a folder and set it as your working directory with `cd`. Then, clone the repository: 
`git clone https://github.com/WorknShare/WebApp.git`  

Check your working directory is still the folder you just created. 

Switch to the "develop" branch: `git checkout develop`  
Pull the latest changes: `git pull origin develop`

Now let's run and provision the virtual machine. Run `vagrant up` and wait for completion, watching for possible errors.  
Once the job is finished, check if you can connect to the Virtual Machine via SSH using `vagrant ssh`. If everything went good, you should have a shell of your VM.  

The provision should have installed and configured everything you need to start working. You can access your web server from your host machine via `http://127.0.0.1:4567`. If you want to install manually, change the `boostrap.sh` script to suit your needs and run it.

## Useful information ##

**Mysql root credentials:**  

Username: root  
Password: root

**Mysql laravel credentials:**  

Username: laravel  
Password: secret

**Virtual Machine credentials:**  

Username: vagrant  
Password: vagrant


**Default admin account:**  

This account is created by running the seeders.  

Username: admin@worknshare.fr  
Password: admin

**Running tests:**  

You can run the tests using the command : `php ./vendor/phpunit/phpunit/phpunit` when your current directory is the root of the project.

**Shutting down the VM:**  

In order to shutdown the VM, **don't use the `shutdown` command!**  
If you're connected to your VM via SSH, clone the connection with `exit`, check your working directory is the project's root and run `vagrant halt`.