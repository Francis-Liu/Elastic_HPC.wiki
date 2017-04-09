Install Condor

    sudo vim /etc/apt/sources.list; # add deb [arch=amd64] http://research.cs.wisc.edu/htcondor/ubuntu/stable/ trusty contrib
    wget -qO - http://research.cs.wisc.edu/htcondor/ubuntu/HTCondor-Release.gpg.key | sudo apt-key add -
    sudo apt-get update
    sudo apt-get install condor
    sudo vim /etc/condor/condor_config
    sudo vim /etc/hosts; # change entry
    sudo /etc/init.d/condor restart