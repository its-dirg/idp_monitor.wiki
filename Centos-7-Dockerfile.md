Here is a Dockerfile, respectively short note about packages required by idp_monitor when building Dockerfile on top of Centos 7 official image. [https://hub.docker.com/_/centos/](https://hub.docker.com/_/centos/)

`
FROM centos:7

MAINTAINER your-name@domain

#List of all prerequisites (YUM and PIP packages):
#EPEL installed first to get package with python-pip

RUN rpm -iUvh http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-8.noarch.rpm ;\
    yum -y install gcc libgcc openssl openssl-devel openssl-libs vim python python-devel python-setuptools python-pip xmlsec1 xmlsec1-openssl python-beautifulsoup4 ;\
    pip install --upgrade pip ;\
    pip install CherryPy mechanize ;\
    pip install pysaml2 ;\
    pip list --format=columns
`