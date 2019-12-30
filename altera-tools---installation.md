VirtualBix Links: \
https://download.virtualbox.org/virtualbox/5.2.8/ \
https://gist.github.com/larsar/1687725 \
https://www.tutorialspoint.com/virtualization2.0/virtualization2.0_virtualbox.htm \
https://www.virtualbox.org/manual/ \
https://www.makeuseof.com/tag/how-to-use-virtualbox/

Altera Tools Links: \
https://fpgawiki.intel.com/wiki/Quartus_for_Linux \
http://insights.sigasi.com/tech/installing-quartus-64-bit-linux-system.html \
https://www.intel.com/content/www/us/en/programmable/support/support-resources/knowledge-base/solutions/rd05302012_638.html \
http://www.dmi.unict.it/~scollo/slidy/sd-2018/sd_e01/tips/QuartusInstall.txt \
http://www.armadeus.org/wiki/index.php?title=Quartus_installation_on_Linux \
https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/manual/quartus_unix.pdf \
https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/manual/quartus_unix.pdf

1. Set up YUM repos (see [yum & repos](https://github.com/alex-aleyan/OS-VirtualBox-RHEL6/wiki/yum-&-repos))
1. Configure Shared Directory in VM:
    1. On Guest OS (centos running within VirtualBox): 
        1. mount __VBoxGuestAdditions_5.2.8.iso__ as a CD Drive and run the __VBoxLinuxAdditions.run__
        1. create shared directory
    1. On windows side: 
        1. drop altera's __*.run__ files into shared directory.
1. install __32-bit libs__ and utils using the __install_32bit_libs.sh__ :
    ```
    #!/bin/bash
    
    install_these_libs=(
    libc.i686
    glibc.i686
    libXext.i686
    libX11.i686
    libXau.i686
    libXdmcp.i686
    freetype.i686
    fontconfig.i686
    libpng.i686 
    libSM.i686
    expat.i686
    libXft.i686
    ncurses-libs.i686
    libstdc++*
    libstdc++*686
    )

    yum install ${install_these_libs[@]}
    ```
1. Install __Quartus__ and rest of altera tools prior installing the Monitor Program!
1. To fix the ```/bin/bash``` error, run this command ```sed -i -e 's/\r$//' /opt/tools/intelFPGA_lite/16.1/quartus/bin/up_hps```