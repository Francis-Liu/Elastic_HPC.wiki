Install Condor

    sudo vim /etc/apt/sources.list; # add deb [arch=amd64] http://research.cs.wisc.edu/htcondor/ubuntu/stable/ trusty contrib
    wget -qO - http://research.cs.wisc.edu/htcondor/ubuntu/HTCondor-Release.gpg.key | sudo apt-key add -
    sudo apt-get update
    sudo apt-get install condor
    sudo vim /etc/condor/condor_config; # change CONDOR_HOST = HEAD NODE IP, add DAEMON_LIST = MASTER, STARTD, add hostip, hostname to ALLOW_WRITE
    sudo vim /etc/hosts; # change the 'public_ip localhost' entry
    sudo /etc/init.d/condor restart
    sudo condor_reconfig

Important Files and Directories

    $ condor_config_val STARTD_LOG
    /var/log/condor/StartLog
    $ ls /etc/condor
    condor_config  config.d  ganglia.d