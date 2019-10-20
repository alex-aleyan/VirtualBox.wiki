
### Copy the repos from DVD1 and DVD2 to a local diretory:
```
cp -r /media/dvd1/* /repo/centos/
cp -r /media/dvd2/Packages* /repo/centos/
```

###  SAY SOMETHING
```
Create the repo file:

[root@z_book_vm altera]# cat /etc/yum.repos.d/CentOS-DVD.repo 


# CentOS-Media.repo
#
#  This repo can be used with mounted DVD media, verify the mount point for
#  CentOS-6.  You can use this repo and yum to install items directly off the
#  DVD ISO that we release.
#
# To use this repo, put in your DVD and use it with the other repos too:
#  yum --enablerepo=c6-media [command]
#  
# or for ONLY the media repo, do this:
#
#  yum --disablerepo=\* --enablerepo=c6-media [command]
 
[centos6-DVD]
name=CentOS-$releasever - Media
baseurl=file:///repo/centos
gpgcheck=0
enabled=1
```

### SAY SOMETHING

```
createrepo --update /repo/centos/
rm -rf /var/cache/yum/*
yum clean all
yum repolist all           (yum-config-manager --disable dvd1)
```
