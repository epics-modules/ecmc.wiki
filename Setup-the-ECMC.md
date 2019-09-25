This page will describe a bit complicated procedure if one should not be familiar with the standard EPICS building system. However, we will show these steps with commands, which one can use them to follow up these exact steps by oneself. 


## Setup `EtherLab EtherCAT Master`
### Clone `etherlabmaster` and set a dedicated network port to it. 

* Select one network device for an ethercat master. For example, I have selected `enp4s0` as the master via
```
$ ip link
....
2: enp4s0: <NO-CARRIER,BROADCAST,MULTICAST,UP> ...
....
```
* Clone it and `cd` into `etherlabmaster`
```
$ git clone https://github.com/icshwi/etherlabmaster
$ cd etherlabmaster
```
* Set the master device 
```
etherlabmaster (master)$ echo "ETHERCAT_MASTER0=enp4s0" > ethercatmaster.local
```
This local file will override the `ETHERCAT_MASTER0` variable in `scripts/ethercatmaster.conf`

### Configure the ethercat master
There are many options which one can select, but we don't test them all. Thus, we recommend to use the default one instead of customized one. Once we understand how one configure the etherlab ethercat master, one could this with various options. 

* Check the default options 
```
etherlabmaster (master) $ make showopts
```
Please see [README.md](https://github.com/icshwi/etherlabmaster/blob/master/README.md) for more detailed options. 

* Do initialization
This step allows us to download the upstream etherlab master codes from https://sourceforge.net/projects/etherlabmaster/. One needs to install `m4`, `mercurial`, `autoconf`, and other packages. 

```
etherlabmaster (master) $ make init
```
* Build \& Install 
```
etherlabmaster (master) $ make build
etherlabmaster (master)$ make install
```
## Setup `EPICS BASE`

## Setup `EPICS module : asyn`

## Setup `EPICS module : ecmc` 