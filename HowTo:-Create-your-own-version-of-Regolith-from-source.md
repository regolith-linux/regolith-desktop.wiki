A primary goal of Regolith is to enable more people to create their own unique desktop experience.  What is installed to get the Regolith environment is simply a series of Debian packages for Ubuntu provided in a set of [Private Package Repositories](https://help.launchpad.net/Packaging/PPA?action=show&redirect=PPA) (PPA).  In `regolith-desktop` there is a shell script `build.sh` that will produce packages and publish them to a PPA. The script simply automates the task of checking out, building, and publishing packages as [described here](http://packaging.ubuntu.com/html/packaging-new-software.html). Anyone can fork any of the Regolith repos, make changes, and use the script to produce their own variant of Regolith.  The following steps assume you're building Regolith in a Ubuntu 18.04+ system.

1. [Create an Ubuntu PPA](https://askubuntu.com/a/71516).
1. Install and configure your system to build Debian packages.<br/>`sudo apt install build-essential debhelper dh-make devscripts git gnupg quilt`
2. Check out the `regolith-desktop` package.<br/>`git clone https://github.com/regolith-linux/regolith-desktop.git && cd regolith-desktop`
3. Take a look at `package-model.json`, it defines where the packages should be built from. To customize Regolith, you'll need to update one or more of these repos to point to your own fork (depending on what you want to change).  For this exercise we will use the package model as-is.
4. Run the build script.<br/>`./build.sh package-model.json ppa:<your Launchpad.net username>/<your PPA name> /tmp/regolith-build`
5. After some time, the script will complete.  Refresh the PPA web page and you'll see many packages have been uploaded into your PPA. Check the package details via the PPA Web UI and you may see that some packages are still in the process of building.  You'll need to wait until this process completes before being able to test them.
6. You'll notice most or all of the packages are built for a specific version of Ubuntu, such as `disco`.  Depending on which Ubuntu version you wish to target, you may want to **copy packages** using the PPA web UI.  Your PPA must provide all packages for the version of Ubuntu you wish to support.
7. Once you have the packages for the version of Ubuntu you wish to target, add your PPA to a test system to verify it works.<br/>`sudo add-apt-repository ppa:<your Launchpad.net username>/<your PPA name>`
8. Now install Regolith desktop from your PPA.<br/>`sudo apt install regolith-desktop`
9. You may notice that some packages are missing and the installation cannot proceed.  This is because some packages that Regolith depends on are provided by others.  There are two ways of resolving this: Either copy the missing packages into your PPA (via the PPA Web UI), or add the other PPAs into your system.  At the time of writing this, the only required PPA is `snwh/ppa` which hosts icons.  To add this PPA run:<br/>`sudo add-apt-repository -u ppa:snwh/ppa`.  
9. Now try and install `regolith-desktop` again.  This time it should complete successfully.  Reboot and login with the Regolith session to complete the test.

### Next Steps

Now that you've built your own Regolith, fork the repositories that you want to change, update the `package-model.json` to refer to your forks, and run the build script when you're ready to test your changes.
