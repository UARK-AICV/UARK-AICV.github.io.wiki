# Issac sim/Omniverse Install

If you're planning to install **Isaac Sim**, you've come to the **right** place!

**Note:** NVIDIA often updates their package names, application names, and the GUI. If you encounter any difficulties following this guide, it may be time to update this document. Feel free to make any necessary changes.

- Prior Knowledge about NVIDIA Omniverse

    Omniverse is a platform designed for real-time collaboration across multiple GPUs. There are ~~too many~~ sooooo many things we can do. It is very important and useful to comprehend an interactions of each components.  For Isaac Sim, we utilize Omniverse (of course), Nucleus, Cache, and Isaac Sim itself.

    Nucleus serves as the collaboration database. It enables multiple users to connect across various applications simultaneously (note: the enterprise version is required for two or more collaborators).

    Understanding USD (Universal Scene Description) is also vital. We highly recommend following one of these tutorials: [tut_usd_tutorials](https://openusd.org/release/tut_usd_tutorials.html) or [Getting Started with USD](https://courses.nvidia.com/courses/course-v1:DLI+S-FX-02+V1/)

---

### Install Omniverse Launcher

The Omniverse Launcher facilitates easy management and updates of Omniverse apps. You can download it [here](https://www.nvidia.com/en-us/omniverse/download/) or by searching for _Omniverse SDK download_. You will need to complete a registration form before downloading the Omniverse installer.

Creating an NVIDIA account is required. After agreeing to the licensing terms, you will gain access to the Omniverse Launcher.

## Install Omniverse Cache

Omniverse Cache is used for asset caching. To install it, open the Omniverse Launcher and click on **`EXCHANGE`** at the top bar. Search for 'cache' and proceed with the installation.

> Verify your installation at [http://localhost:3080/](http://localhost:3080/). If you see an interface similar to the image below, your installation has been successful.
> ![cache_img](https://github.com/UARK-AICV/UARK-AICV.github.io/assets/82101753/e7a62027-5d3b-4832-b68b-b8bd3fba3494)


## Install Omniverse Nucleus

Omniverse Nucleus serves as the database for downloading robot assets from NVIDIA. To install it, select `NUCLEUS` from the top bar in the Omniverse Launcher and then choose 'Add Local Nucleus Service'. 

![nucleus](https://github.com/UARK-AICV/UARK-AICV.github.io/assets/82101753/bc4425d1-9fa0-4e31-bd2b-2ac65fbf99fc)

You will be prompted to set a data path and create an administrator account. This account information may differ from your NVIDIA account and is specifically used for NUCLEUS access.

> Confirm your installation at [http://localhost:34080/](http://localhost:34080/nucleus://localhost/).  If you find a NVIDIA directory at [localhost/NVIDIA/](http://localhost:34080/omniverse://localhost/NVIDIA/), your installation has been successful.
> 
> ![image](https://github.com/UARK-AICV/UARK-AICV.github.io/assets/82101753/a926dbde-cb62-4a72-b646-e6872fa851fa)
---

## 1. Install Isaac sim from Omniverse launcher
To install it, open the Omniverse Launcher and click on **`EXCHANGE`** at the top bar. Search for 'sim' and proceed with the installation.

> Note: If you aim to replicate previous work, it is strongly recommended to use the same version of Isaac Sim that was used in that work.

## 2. Install Isaac sim with docker
Be aware of the limitations when using Isaac Sim with Docker. To my knowledge, its primary constraint is related to running programs that require visualization. If you have insights or advice on this matter, please feel free to reach out to me at thanyu@uark.edu.

WIP Taisei

## Reference:
