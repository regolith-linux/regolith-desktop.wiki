Upgrading from Ubuntu 18.04, 18.10, or 19.04 to 19.10 requires a little extra work as a breaking change was introduced to the GNOME code that integrates with i3.  

1. If the standard Ubuntu session is not installed, install it:<br/>`$ sudo apt install ubuntu-session`.  (If you have it already installed this should cause no harm.)
2. Perform the upgrade to 19.10.
3. After rebooting, log into the stock Ubuntu session, not Regolith.
4. Re-add the PPA, as the installation process removed it:<br/>`$ sudo add-apt-repository ppa:kgilmer/regolith-stable`
5. Upgrade Regolith to the latest version:<br/>`$ sudo apt upgrade`
6. Reboot, and now select the Regolith session at the login screen.

NOTE: Some users have reported that `regolith-desktop` is automatically uninstalled during the upgrade.  If this happens, simply run `sudo apt install --reinstall regolith-desktop` after the upgrade completes to restore the Regolith desktop session.