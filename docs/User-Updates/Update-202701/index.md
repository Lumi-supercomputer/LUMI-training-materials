# Changes after the January 2027 maintenance


## Changes in short

Significant parts of the system software have been updated in order to get a more stable and up-to-date system after the maintenance break, able to support future security updates.

-   The operating system is now SUSE Enterprise Linux 15 SP7 on the login nodes
    (formerly SP6), and the matching version of Cray Operating System on the
    compute nodes.

-   Slurm has been upgraded to a version 26.05.6.

-   The Slingshot host software has been updated, including a newer libfabric version.

-   The system-installed version of ROCm(tm) is 7.2.4 with corresponding driver
    from the 30.30 series, which is 
    [compatible with ROCm(tm) 6.3.x till 10.2.0](https://instinct.docs.amd.com/projects/amdgpu-docs/en/latest/compatibility/compatibility-matrix.html),
    and maybe even more future versions but as these are not released yet, no 
    information is available.

    Note that any future driver update, should there be another driver update, will
    break compatibility with all versions prior to ROCm(tm) 7.0.

-   The default programming environment is 26.03, which fully supports ROCm(tm) 7.

    As the 26.03 programming environment is not fully compatible with the new generation
    flang Fortran compiler, we will build LUMI toolchains using a LUST-installed `rocm/7.0.3`
    module where it was possible to replace the new generation flang compiler with the 
    classic flang compiler. This is discussed [further below in this document](#new-software-stacks-after-the-update).

    The Cray compilers in 25.03 are based on clang/LLVM 21. 
    The GCC version for the 26.03 version of the programming environment is still 14.3.0, 
    and AOCC has been upgraded to 5.2.0 which is just a minor bug fix release of 5.0.0 and
    still based on the same version of clang and classic flang (the 17 series).
 
As part of the update, older versions of the Programming Environment that are not fully functional anymore 
have been removed from the system. *In this update, versions 23.09 and 24.03 have been removed,* 
as are older versions of AOCC (3.2 and 4.1) and of gcc (12 and 13) as they correspond to those programming environments. 
In principle, it is possible to recover those Cray Programming Environment versions via CPE containers, 
but their matching ROCm(tm) versions are 
unsupported and will likely not be fully functional and MPI and RCCL may also fail so 
the LUST will not be able to support you with issues.

Note that 26.03 is the only version we can fully support, so users are recommended to move on to these
versions and any advice from the support team if something does not work, will be to try using that version
first. 
We [discuss below](#what-about-the-older-software-stacks) how you might still be able to run software
compiled with 25.03 or 25.09.
 
For users of AI software, the containers that were provided in the CSC software stack or via 
`/appl/local/containers` will no longer work and users should switch to the most recent versions of the LUMI AI Factory containers. 
Though all use compatible ROCm(tm) versions, it is at this point not clear yet if their RCCL plugin will need to be updated,
so use with caution initially. You may have to wait for updated versions and hence may have to rebuild your own containers
or virtual environments built on top of them.


## New software stacks after the update

The default version of the HPE Cray Programming Environment after the January 2027 update is 26.03. 
This is also the last version of the CPE in this form that HPE will ever produce and hence we expect
to carry it on till the end of the life of LUMI.

This version of the CPE is developed specifically for ROCm(tm) 7.0. Hence we have a major version update
of ROCm(tm), which has serious consequences for older versions of the CPE.

Even though ROCm(tm) switched to the new generation Fortran flang compiler by default in ROCm(tm) 7.0,
the Cray Programming Environment does not yet support the new-generation flang compiler, and still 
relies on the classic flang (based on the PGI front-end). In 7.0 though, AMD still provided a package
to switch back to the classic flang compiler.

Even though the CPE is developed specifically for ROCm(tm) 7.0, the default system version of ROCm(tm) is
7.2.4, hoping for a longer upgrade capability to future versions of ROCm(tm) without having to update
drivers. This has some consequences for MPI use though. It turns out that the GTL component of Cray MPICH,
which is responsible for GPU-aware MPI, is not fully compatible with ROCm(tm) 7.2. Therefore, when running
applications compiled for GPU, users should set the environment variable

```
export HSA_ENABLE_IPC_MODE_LEGACY=1
```

We also provide a separate `rocm/7.0.3` module to use with Cray MPICH instead. It is available either after
loading `CrayEnv` or after loading `LUMI/25.03 partition/G`. This module still provides the classic flang
compiler so that 

We have two versions of the LUMI software stack that make use of the 26.03 CPE:

-   `LUMI/26.03` is a version that uses the LUST-installed `rocm/7.0.3` which is fully compatible with
    `cray-mpich/9.1.0`, the MPI module of CPE 26.03. So users do not need to set the environment variable
    `HSA_ENABLE_IPC_MODE_LEGACY`.

    As our own ROCm(tm) 7.0.3 module provides the classic flang compiler rather than the default new
    generation flang compiler, this stack still supports Fortran programming with the Cray PE.

-   `LUMI/26.04` has a somewhat misleading name as it still uses CPE 26.03, but now combined with the
    system-installed `rocm/7.2.4` module. So in this case, when running GPU software with MPI, users should
    set 

    ```
    export HSA_ENABLE_IPC_MODE_LEGACY=1
    ```

    besides the usual environment variables for NIC selection and enabling of GPU-aware MPI (if the latter is
    desired).

    This LUMI stack cannot support the ROCm(tm) Fortran compiler as there are no proper Fortran interfaces for 
    Cray MPICH and LibSci for this compiler and as there are known issues with LibSci also. 

Both versions of the software stack use the same packages in the central software stack, so there is no reason
to use 26.04 for software that runs on LUMI-C or the login nodes only.

Rather than focussing on a solution to enable Fortran programming with the ROCm(tm) compilers from version 7.2.4,\
the LUMI User Support Team will focus their attention on bringing even newer versions of that compiler to LUMI 
as this compiler is still quickly evolving. In fact, AMD has already made some installations for which you can
find modules after

```
module use /pfs/lustrep3/scratch/project_462000394/amd-sw/modules
```

and LUST has already developed a [`AMD-flang-experimental`](https://lumi-supercomputer.github.io/LUMI-EasyBuild-docs/a/AMD-flang-experimental/) module. MPI may not yet be fully functional though in these modules, and other modules
from the Cray Programming environment cannot be used with it.

!!! note "Preview for users"
    Two [user-installable CPE containers](https://lumi-supercomputer.github.io/LUMI-EasyBuild-docs/c/ccpe/)
    currently provide a preview of these stacks:

    -   [`ccpe/26.03-noRocm-SP7-LUMI`](https://lumi-supercomputer.github.io/LUMI-EasyBuild-docs/c/ccpe/ccpe-26.03-noRocm-SP7-LUMI/)
        is the smaller of the two but only provides access to `LUMI/26.03`. Note that the software stack is not
        installed in the container itself, but bind-mounted. The module takes care of setting all necessary bind
        mounts.

    -   [`ccpe/26.03-rocm-7.2.4-SP7-LUMI`](https://lumi-supercomputer.github.io/LUMI-EasyBuild-docs/c/ccpe/ccpe-26.03-rocm-7.2.4-SP7-LUMI/)
        has a `rocm/7.2.4` module installed in the container and provides access to both the `LUMI/26.03` and `LUMI/26.04`
        software stacks. Just as in the other container, the software stacks are not installed in the container itself,
        but bind-mounted, with the module taking care of all necessary bind mounts.


## What about the older software stacks?

23.09 and 24.03 are very old versions of the HPE Cray Programming Environment. 
They were already unsupported after the January 2026 update and have now been completely removed.
They are for versions of ROCm(tm) that are no longer compatible with the system, and some toolchains
already had MPI issues before the update.

With 25.03 and 25.09, the situation is a bit more complicated:

-   25.03 is really designed for ROCm(tm) 6.2, but we ran it on the system with ROCm(tm) 6.3.
    That went fine for most users, but some codes had issues and needed to revert to ROCm(tm) 6.2
    via a module LUST provided.

    Programs that needed that fallback are unlikely to still work. Other programs may or may not
    still work. We have provided a replacement in the software stacks (in `CrayEnv` and 
    `LUMI/25.03 partiton/G`) for the `rocm/6.3.4` module as that is not longer in its usual place
    in `/opt/rocm-6.3.4`.

-   25.09 is designed for ROCm(tm) 6.4. Therefore we already used a LUST-installed `rocm/6.4.4` 
    module which is on the system as before.

The other crucial component that often fails after an update, is the MPI library. This library can
introduce issues in three different ways:

1.  The MPI library talks to libfabric and other components in the network stack. The network stack
    has been upgraded, so older MPI libraries may fail to work properly on the new network stack.

    LUST has not yet had the opportunity to test this at scale.

2.  The MPI library talks to the xpmem libraries on the system. This library, and the matching Linux kernel
    module, have also been upgraded which may result in issues.

    LUST has not yet had the opportunity to test this at scale.

3.  For applications compiled with GPU support (the `rocm` module loaded), the MPI library uses a component
    called the GPU Transfer Library or GTL. This component is the `libmpi_gtl_hsa.so` library which in 
    turn links to `libamdhip64.so.6` for a GTL built for ROCm(tm) 6.x but 
    `libamdhip64.so.7` for a GTL built for ROCm(tm) 7.x. 

    Code compiled with the 25.03 or 25.09 programming environments should use an MPI library that uses a GTL
    that links to the ROCm(t,) 6.x libraries, as otherwise you risk loading two different versions of `libamdhip64.so`
    in the application which may cause serious issues at runtime.

Given ABI compatibility between MPICH-based libraries, the first two points in this list encourage to 
use the newest MPI implementation available as that is tuned for the current libfabric and xpmem libraries.
However, for GPU applications point 3 forces to stick to older versions compatible with the ROCm(tm) version
that is used to build the application.

HPE also does not have a single MPI library for all compilers. Even though the binary interface is the same 
for all MPICH libraries on LUMI (with newer ones being a superset of older ones), they may still interfere 
with the runtime libraries of the compiler and hence HPE provides libraries compiled with each compiler family
with a different name. For the GNU compilers the situation is even more complex as they have changed name 
depending on which group of versions they were meant for, while HPE is no longer doing that for 26.03. 
So the MPI libraries for `PrgEnv-gnu`/`cpeGNU` in 25.03 and 25.09 were `libmpi_gnu_123.so` (supporting GCC 12.3
and above) while the one for 26.03 is simply `libmpi_gnu.so` (and similar naming conventions for other 
the Fortran interface library). In fact, other libraries in the PE may also have different names and 
even different ABI version expressed as a number after `.so` for the same compiler.

Combine this with what is explained in one of the last slides of the CPE lecture of our regular intro course,
["Warning 1: You do not always get what you expect...](https://lumi-supercomputer.github.io/LUMI-training-materials/2day-20261109/102-CPE/#warning-1-you-do-not-always-get-what-you-expect),
you can see that the perfect storm is brewing and that the advice on how to run older code, will not be easy.

We need to distinguish between code compiled for LUMI-C or the large memory nodes without the ROCm(tm) module 
(`partition/C` and `partition/L` in ) and code compiled with (`partition/G` in the LUMI stacks):

-   Code compiled without ROCm(tm) support:

    -   In principle the default libraries should work.

        -   For `PrgEnv-cray`/`cpeCray` and `PrgEnv-aocc`/`cpeAOCC`, the default libraries are 
            the MPI libraries from Cray MPICH 9.1.0, the Cray MPICH version of 26.03.

        -   For `PrgEnv-gnu`/`cpeGNU`, the situation is a bit more complex as there was a change
            of the library name between 25.09 and 26.03.

            -   For programs compiled with 25.03 or 25.09, the default libraries are the ones from
                ***TOCHECK AS THIS MAY HAVE CHANGED*** Cray MPICH 8.1.32, the MPI version of 
                25.03.

                Unfortunately, these are not tested by HPE with the current libfabric and xpmem
                libraries, so problems cannot be entirely excluded and further testing is required.

                Should MPI not work properly, the only thing that can be done is to recompile with
                26.03. As the version of the GNU compiler remained the same as in 25.03 and 25.09,
                this should not pose major issues, though some of the dependencies in the LUMI stacks
                have of course been updated to newer versions.

            -   Only programs compiled with 26.03 (which includes programs compiled in `LUMI/26.04`)
                will also use the MPI libraries from Cray MPICH 9.1.0, so from 26.03.

    -   You can always run with the exact libraries meant for each toolchain by (re-)loading
        `lumi-CrayPath` after loading all modules, something you already had to do for 25.09 before
        the system update, or any of the other tricks explained in the
        ["Warning 1: You do not always get what you expect...](https://lumi-supercomputer.github.io/LUMI-training-materials/2day-20261109/102-CPE/#warning-1-you-do-not-always-get-what-you-expect) slide above.

-   Code compiled with ROCm(tm) support:

    The situation is now more complicated. MPI-based compiled with 25.03 or 25.09 cannot run with the
    GTL library from 26.03, which is the default GTL library on the system. Running in this configuration
    is already known to produce memory allocation-related errors and ultimately segfaults.

    So for code compiled in 25.03 or 26.03 with a `rocm` module loaded, users should always (e-)load 
    `lumi-CrayPath` after loading all other modules or use any of the equivalent tricks.

    Only time will tell if the MPI library that is used that way is also fully compatible with the current
    libfabric and xpmem libraries. When LUMI came online after the system maintenance, the LUMI User Support Team
    had not yet had the opportunity to run any test at scale.

Note that as we have no upstream support anymore for 25.03 and 25.09, the default answer when something does not
work anymore, will be to first try with 26.03, and also to switch to a newer version of your application if it
does not compile with the newest compilers.

<!--
Very complicated for GPU:

-   cpeAMD: Default libraries cause segfaults in gpu_check, lumi-CrayPath works.
-   cpeCray: Default libraries actually work strangely enough and there is no sign of linking libamdhip64.so.7.
-   cpeGNU: Default libraries cause segfaults, and in this case the MPI library from 8.1.32 is used but the
    GTL from 26.03, while lumi-CrayPath works.
-->