Official releases of binaries for Linux, Mac, and Windows can be found on [the releases page](https://github.com/ninja-build/ninja/releases).

## Package managers

**Warning**: depending on the source, the binary releases from package managers may be out of date.

### Linux

* [Arch](https://archlinux.org/packages/?name=ninja): 

```bash
pacman -S ninja
```

* Debian/Ubuntu:
 
```bash
apt-get install ninja-build
```

* Fedora: 

```bash
dnf install ninja-build
```

* Rocky

```bash
dnf install dnf-plugins-core

# Rocky 8
dnf config-manager --set-enabled powertools
# Rocky 9+
dnf config-manager --set-enabled crb

dnf install ninja-build
```

* Gentoo: 

```bash
emerge dev-build/ninja
```

* Opensuse: 

```bash
zypper in ninja
```

* Alpine:
 
```bash
apk add ninja
```

* Void: 

```bash
xbps-install -S ninja
```

* [Nix/NixOS](https://search.nixos.org/packages?show=ninja&query=ninja)

### Mac

* [HomeBrew](https://formulae.brew.sh/formula/ninja):

```bash
brew install ninja
```

* [MacPorts](https://ports.macports.org/port/ninja/):

```bash
port install ninja
```

### FreeBSD

```bash 
pkg install ninja
```

### Windows

* [WinGet](https://github.com/microsoft/winget-cli)
```bash
winget install Ninja-build.Ninja
```

* [Chocolatey](https://chocolatey.org/packages/ninja):

```bash
choco install ninja
```

* [Scoop](https://github.com/ScoopInstaller/Main/blob/master/bucket/ninja.json):

```bash
scoop install ninja
```

### User-Level Package Managers

* [Conda](https://anaconda.org/conda-forge/ninja):

```bash
conda install -c conda-forge ninja
```

* [Pip](https://pypi.org/project/ninja):

```bash
python -m pip install ninja
```

* [Spack](https://spack.readthedocs.io/en/latest/package_list.html#ninja): 

```bash
spack install ninja
```
