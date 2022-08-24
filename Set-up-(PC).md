1. Install [Cygwin Shell (basic software)](https://www.cygwin.com/)

> Note that running the cygwin shell “as administrator” prevents some pop-ups during provisioning the first time or two you run the guest but it seems you can run the cygwin shell normally and it will set up networking properly as long as you can provide the administrative password on your computer.
    
2. [Install Vagrant](https://www.vagrantup.com/downloads.html).
   
3. [Install VirtualBox](https://www.virtualbox.org/wiki/Downloads).

4. Run cygwin shell, then enter commands

``vagrant --version``
>Should display a valid version number if vagrant and cygwin are installed properly.
   
5. Create a folder to hold the guest system (drupal VM) definition. This describes the base VM to be created and the setup of the Drupal web server within that VM once it has been setup. Using the cygwin shell window, make that folder your working directory:
        
``cd /cygdrive/c/projects/vb_box_defs``
>Note that Unix-like shells, including cygwin’s bash shell, use forward slash (/) as a separator in folder paths instead of the backslash used in Windows (\).
        
6. Using your browser, download the drupal-vm software: Visit https://github.com/geerlingguy/drupal-vm, unzip drupal-vm-6.0.4.zip, and adjust the name as needed.
>Find the “latest release information” on the project page and click on the release number.
>On the page shown scroll down to the “release assets”. Find the source ZIP. Right click and download it. Navigate to the folder created above and save the >download there. You should now have a file named something like drupal-vm-6.0.4.zip stored in the vb_box_defs folder (the version number portion of the >name, 6.0.4, may change).
        unzip drupal-vm-6.0.4.zip
            Adjust the name of the downloaded zip file as needed. This will unpack the downloaded software into a folder called something like drupal-vm-6.0.4.
    
7. Customize DrupalVM to run the GIAMedia Drupal configuration. [link to custom config file]
>Download the Config file and then put it into the DrupalVM folder.

8. Using a command shell (Cygwin), change your working directory to be the folder just created that now contains the custom GIAMedia config.yml file. Then start vagrant to create the VM and set up the GIAMedia Drupal server on the VM.
    
``cd /cygdrive/c/projects/vb_box_defs/drupal-vm-6.0.4``

>cd - change directory - you may have to adapt the path to match your file names.

``vagrant up``

>The first time you set up a VM using Vagrant, it will attempt to set up virtual networking (within your host computer). This is necessary so that your >browser and terminal window can connect to the VM. You will probably be prompted to enter an administrative password on your host computer to grant >permission for this virtual network to be set up.


9. Now connect to a command shell on the vagrant VM using
``vagrant ssh``. The VM is a contained virtual machine running Linux. When you connect to it, you will be running a bash shell for the vagrant user account on that machine. That account is used in this VM to run the Drupal web service so, when connected using the vagrant account, you have the required permissions to adjust the configuration of the web site using shell commands. Now that the VM is running, it is also running the DrupalVM web sites and has been connected to a virtual network within your (real) computer. Therefore, you should be able to connect your web browser to this local server. Depending on your computer’s operating system, the provisioning of the VM may have set up host names so that your browser will recognize new web addresses for the DrupalVM websites. Now that the VM is running, it is also running the DrupalVM web sites and has been connected to a virtual network within your (real) computer. Therefore, you should be able to connect your web browser to this local server. Depending on your computer’s operating system, the provisioning of the VM may have set up host names so that your browser will recognize new web addresses for the DrupalVM websites.

10. Try to connect to: http://drupalvm.test/. If that fails, try to connect to the site using the IP address configured on the virtual network: http://192.168.88.88/.

>If you can connect to the named URL, your VM and website are up and running. Great! If you can only connect to the site using the IP address directly, the >provisioning failed to automatically update your (host) computers configuration to recognize the web site’s address. You can do this manually by using a >text editor to add the following line to the /etc/hosts file on your computer:

``192.168.88.88 drupalvm.test``

11. Test the named URL again. You should be able to connect to the VM’s web site now.

>See section 3 below for the administrative user account and password for the website. To login in add /user to the website URL.

``192.168.88.88 drupalvm.test/user``

On most running GIAMedia sites, a user menu has been added for the anonymous user that places “login” and “register” links at the top right of the main page of the website. But not here, so you need to know the URL to login.