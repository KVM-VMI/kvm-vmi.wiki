This Wiki page will help you setup KVM-VMI.

# Overview

To remove any ambiguity with the naming, you are going setup the `KVMi` (KVM introspection subsystem) version of KVM-VMI.

This repository contains 2 different/incompatible VMI patches for KVM:
- `Nitro`
- `KVMi`

KVM-VMI started with VMI patches from a project called [`Nitro`](https://www.sec.in.tum.de/assets/staff/pfoh/PfohSchneider2011a.pdf).

`Nitro` is not maintained anymore, and a new set of patches (with a completely different API) has been developed by BitDefender and proposed on the official KVM mailing list.
This new version is named `KVMi`.
The review and integration of the patches is still ongoing at this point.

Note: A submodule named `nitro` is still versioned in [KVM-VMI](https://github.com/KVM-VMI/kvm-vmi/tree/kvmi), but it is not used.

# Cloning the sources

First let's make sure that we have the repository, on the right branches.

If you **haven't** cloned `KVM-VMI` yet, use the following command:
~~~
$ git clone https://github.com/KVM-VMI/kvm-vmi.git --recursive --branch kvmi
~~~

If you have a already cloned the main repo, let's make everyone is one the `kvmi` branch

~~~
$ cd kvm-vmi
$ git checkout kvmi
$ git submodule update
~~~

This setup will help you configure 3 components:
- `KVM`
- `QEMU`
- `LibVMI`

# Vagrant - Virtual Machine based setup

[Vagrant](https://www.vagrantup.com/) is tool that helps create reproductible dev environment.
A Vagrant setup is available for KVM-VMI, and it will configure and install all the components
as well as a test virtual machine for you !

Go to `kvm-vmi/vagrant` and follow the instructions there.

Otherwise, keep reading

# Host based setup

## KVM

You will have to compile and install an entire kernel.
It is not possible to compile the KVM modules usng an "out-of-tree" build.

First we need to install the kernel build dependencies
~~~
$ sudo apt-get install bc fakeroot flex bison libelf-dev libssl-dev ncurses-dev
~~~

Let's configure the kernel
~~~
$ cd kvm-vmi/kvm
$ make olddefconfig
$ make menuconfig
~~~

Apply the following configuration:
~~~
CONFIG_KVM=y
CONFIG_KVM_INTEL=y
CONFIG_KVM_AMD=y
CONFIG_KSM=n
CONFIG_REMOTE_MAPPING=y
CONFIG_KVM_INTROSPECTION=y
~~~

Build and install the kernel
~~~
$ make -j4 bzImage
$ make -j4 modules
$ sudo make modules_install
$ sudo make install
~~~

Reboot.
Run `uname -a`
You should be on kernel `4.20.0-kvmi+`