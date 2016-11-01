# TL;DR

1. Install Docker, git, and git-lfs (and Nvidia drivers and nvidia-docker in Linux)
2. `git clone --recursive git@github.com:visionsystemsinc/voxel_globe.git`
3. `cd voxel_globe`
4. `./just install`
5. `./just start`

You should only ever run `./just install` once. See [here](Updating-VoxelGlobe) for instructions on how to upgrade to the latest version of VoxelGlobe.

# Supported Operating Systems

Linux, Windows, and Mac are supported for running the VoxelGlobe Server. Many of the algorithms require GPU support, and currently GPU is only supported in Linux. Windows GPU support will probably never be added due to numerous issues (such as [celery](http://docs.celeryproject.org/en/master/whatsnew-4.0.html#removed-features), and GPU Passthrough limitations). Unless technology changes, Windows and Mac will not support GPU use. When VoxelGlobe runs in Windows/Mac, it will default to CPU when possible, and fail when it needs CUDA.

## Requirements

### Linux (Recommended)

1. Nvidia Drivers
    1. Mint - If your graphics card is from Nvidia, perform the following steps to install the Nvidia drivers:
        1. Open the Driver Manager
        2. Choose the Nvidia drivers and wait for them to be installed
        3. Reboot the computer
    2. Other - You generally have a number of ways you can install Nvidia drivers in Linux
        1. Install the CUDA repo and use your package manager to install cuda
            1. Go [here](https://developer.nvidia.com/cuda-downloads)
            2. Select Linux, x86_64, your Operating System or closest equivalent, OS Version, then download the rpm(network) file (local options will work too, but not covered here)
            3. `sudo yum install cuda-repo-rhel7-8.0.44-1.x86_64.rpm`
            4. Install the [EPEL Repo](https://support.rackspace.com/how-to/install-epel-and-additional-repositories-on-centos-and-red-hat/)
            5. `sudo yum install cuda`
        1. **Alternative method:** Install the Nvidia driver for your card from the Nvidia site
            1. Start be by searching [Nvidia](http://www.nvidia.com/Download/index.aspx?lang=en-us) 
            2. For example, if you have a GTX 880M, choose
                - Product Type: GeForce
                - Product Series: GeForce 800M Series (Notebook)
                - Product: GeForce GTX 880M
                - Operating System: Linux 64-bit
                - Language: English (US)
            3. Click "Search"
            4. The most recent version of the driver will show up (you have to go [here](http://www.nvidia.com/object/linux-amd64-display-archive.html) to pick an arbitrary version of the driver
            5. Download the driver, for example, [this is version 367.57](http://us.download.nvidia.com/XFree86/Linux-x86_64/367.57/NVIDIA-Linux-x86_64-367.57.run)
            6. Open up a terminal, and `cd` into the directory where your downloaded the file. Often, this is your "Download" folder, so

                    cd ~/Downloads

            7. Run the installer. For version 367.57, this looks like

                    bash ./NVIDIA-Linux-x86_64-367.57.run

            8. Follow the onscreen instructions, and the drivers should install
        1. **Alternative method:** Install the CUDA repo and use your package manager to install **just** the nvidia driver (untested)
            1. Same as above, but instead of `sudo yum install cuda` try `yum install nvidia-kmod.x86_64 xorg-x11-drv-nvidia.x86_64 xorg-x11-drv-nvidia-gl.x86_64 xorg-x11-drv-nvidia-libs.x86_64`
        4. Ubuntu (Not tested)
            - [Ubuntu Community Instructions](https://help.ubuntu.com/community/BinaryDriverHowto/Nvidia#Installation)
            - [A PPA](http://www.webupd8.org/2016/06/how-to-install-latest-nvidia-drivers-in.html)
2. [Docker](https://docs.docker.com/engine/installation/)
3. [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
4. [Nvidia-Docker](https://github.com/NVIDIA/nvidia-docker#quick-start)
5. [Git-LFS](https://github.com/github/git-lfs/wiki/Installation)
    1. Install git-lfs
        - For Debian operating systems (Ubuntu, Mint, etc...) run

                curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash
                apt-get install git-lfs

        - For Fedora operating systems (RHEL, CentOS, etc...) run

                curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.rpm.sh | sudo bash
                yum install git-lfs

        - If for any reason this does not work, you do not have root, or you are using another operating system, just go  [here](https://github.com/github/git-lfs/releases) and download the latest Linux AMD64 package. Untar the `git-lfs` executable and put it in your path (or run `install.sh` if you do have root).
    2. Run `sudo git lfs install` once, **or** `git lfs install` for every non-root user you want git checkout to work for (probably just your user account).

### Mac

2. [Docker](https://docs.docker.com/engine/installation/)
3. [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
4. [Git-LFS](https://github.com/github/git-lfs/wiki/Installation)
    1. Install git-lfs
        - Click download, and untar the file and run `install.sh`
        - **Or** You can use `brew install git-lfs`
        - If for any reason this does not work, or you do not have permission, just go [here](https://github.com/github/git-lfs/releases) and download the latest Mac AMD64 package. Untar the `git-lfs` executable and put it in your path (or run `install.sh` if you do have permissions).
    2. Run `sudo git lfs install` once, **or** `git lfs install` for every non-root user you want git checkout to work for (probably just your user account).

### Windows

2. [Docker](https://docs.docker.com/engine/installation/)
3. [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
4. [Git-LFS](https://github.com/github/git-lfs/wiki/Installation)
    1. Install git-lfs
        - Go [here](https://git-lfs.github.com/) and click download, and run the installer
        - If for any reason this does not work, you do not have root, or you are using another operating system, just go  [here](https://github.com/github/git-lfs/releases) and download the latest Windows AMD64 package. Unzip the `git-lfs` executable and put it in your path.
    2. As administrator, run `git lfs install --system` once, **or** `git lfs install` for every user you want git checkout to work for (probably just your user account).

# Installation

## Cloning

- The easiest way to clone is to

        git clone --recursive git@github.com:visionsystemsinc/voxel_globe.git

- The quickest way to clone is to

        GIT_LFS_SKIP_SMUDGE=1 git clone --recursive git@github.com:visionsystemsinc/voxel_globe.git
        cd voxel_globe
        git lfs pull

- If you are not set up to do ssh checkout (on github and bitbucket), you can switch the submodules over to http

        git clone http://github.com/visionsystemsinc/voxel_globe.git
        cd voxel_globe
        ./just http-submodules
        git submodule init
        git submodule update

## Setup

Once you are in the voxel_globe repo dir, simply run

```
./just install
```

## Starting

```
./just start
```