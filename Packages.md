# Packages

Ideally, you will want to use precompiled libraries. We prepared PDLib PHP library for some systems. If you have one, proceed. If you don't have it, take a look how to compile it yourself below. So, you will need to add this repo to your sources and to install it:

## Ubuntu Bionic
```bash
echo "deb https://repo.delellis.com.ar bionic bionic" > /etc/apt/sources.list.d/20-pdlib.list
wget -qO - https://repo.delellis.com.ar/repo.gpg.key | sudo apt-key add -
apt update
apt install php7.0-pdlib
```

## Fedora 28 onwards.
```bash
dnf copr enable matias/dlib
dnf install pdlib
```

# Relatively easily

Nextcloud increased the [PHP requirements](https://docs.nextcloud.com/server/latest/admin_manual/installation/system_requirements.html#server) leaving out very popular distributions. Since there are still people who use third party repository to get updated versions of PHP, at least we keep the Dlib packages updated and only having to [compile PDlib](https://github.com/matiasdelellis/facerecognition/wiki/Installation#install-pdlib).

### Ubuntu Xenial
```bash
echo "deb https://repo.delellis.com.ar xenial xenial" > /etc/apt/sources.list.d/20-pdlib.list
wget -qO - https://repo.delellis.com.ar/repo.gpg.key | sudo apt-key add -
apt update
apt install libdlib-dev
```

### Debian stretch
```bash
echo "deb https://repo.delellis.com.ar stretch stretch" > /etc/apt/sources.list.d/20-pdlib.list
wget -qO - https://repo.delellis.com.ar/repo.gpg.key | sudo apt-key add -
apt update
apt install libdlib-dev
```

**NOTE:** You can use real test of these components using the following [tool](https://github.com/matiasdelellis/pdlib-min-test-suite). If this test passes correctly, you can continue with the installation of the application knowing that you really meet the requirements.

Once you did that, you can install FaceRecognition app from [Nextcloud app store](https://apps.nextcloud.com/).
> (It is not possible yet. Try [manual way](https://github.com/matiasdelellis/facerecognition/wiki/Installation#install-facerecognition-app).

Head over to [[Usage]] to see where to start from there!