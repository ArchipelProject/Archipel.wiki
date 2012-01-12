# Build Archipel Node Stateless OS

Building the ISO is very easy. You just have to note that there are two build modes. One is based on Fedora16, the other is based on CentOS6. You need to use the correct distribution to build the according version. **We strongly encourage you to use Fedora16**

## Preparing the build
In your Archipel clone, ensure the `Archipel-Node` submodule is initialized:

```bash
cd Archipel/ArchipelAgent
ls LiveCD
```

If it's empty:

```bash
cd Archipel
git submodule update --init --recursive
```

Create some folder if needed:

```bash
BASEDIR=$(rpm --eval %_topdir)
mkdir -p $BASEDIR/{BUILD,BUILDROOT,RPMS,SOURCES,SPECS,SRPMS}
```

Then be sure all dependencies are installed:

```bash
yum install livecd-tools appliance-tools-minimizer rpm-build createrepo
```

> NOTE: In CentOS mode, your need to install the [[EPEL|http://fedoraproject.org/wiki/EPEL]] repository and `appliance-tools-minimizer` will not be available

## The missing RPM

There is only one package that is not available in CentOS and Fedora, it's the APScheduler python EGG. You need to generate it:

```bash
cd /tmp
mkdir apscheduler
cd apscheduler
wget http://pypi.python.org/packages/source/A/APScheduler/APScheduler-2.0.2.tar.gz
tar -xzf APScheduler-2.0.2.tar.gz
cd APScheduler-2.0.2
python setup.py bdist_rpm
mkdir -p $(rpm --eval %_topdir)/noarch
cp -a dist/APScheduler-2.0.2-1.noarch.rpm $(rpm --eval %_topdir)/noarch
```

Keep it safe if you don't want to regenerate it

> **NOTE**: This process will be soon automated.

## Build!
Then build the ISO:

```bash
cd ArchipelAgent
./buildAgent -Bel
```

* `-B`: build RPMS
* `-e`: export RPMS in Archipel_RPMS folder
* `-l`: build ANSOS

> **NOTE:** If nothing changed in Archipel, and your RPMS are OK, you can just run `./buildAgent -l`

The output will be found in the `ArchipelAgent` folder. 
