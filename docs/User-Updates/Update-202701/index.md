# Expected changes during the January 2027 maintenance

Significant parts of the system software will be updated in order to get a more stable and up-to-date system after the maintenance break.

-   The operating system is now SUSE Enterprise Linux 15 SP7 on the login nodes
    (formerly SP6), and the matching version of Cray Operating System on the
    compute nodes.

-   Slurm will be upgraded to a more recent version.

-   The Slingshot host software will be updated.

-   The system-installed version of ROCm(tm) will be 7.2.4 with corresponding driver.

-   The default programming environment will be 26.03, which fully supports ROCm(tm) 7.

    As the 26.03 programming environment is not fully compatible with the new generation
    flang Fortran compiler, we will build LUMI toolchains using a LUST-installed `rocm/7.0.3`
    module where it was possible to replace the new generation flang compiler with the 
    classic flang compiler.

    The Cray compilers in 25.03 are based on clang/LLVM 21. 
    GCC will remain at a 14.x version, and AOCC will be upgraded to 5.2.0.
 
As part of the update, older versions of the Programming Environment that are not fully functional anymore 
will be removed from the system. *In this update, versions 23.09 and 24.03 will be removed,* 
as will older versions of AOCC (3.2 and 4.1) and of gcc (12 and 13) as they correspond to those programming environments. 
In principle, it is possible to recover those versions via CPE containers, but their matching ROCm(tm) versions are 
unsupported and will likely not be fully functional and MPI and RCCL may also fail so 
the LUST will not be able to support you with issues.
 
Our recommendation is to now already switch to 25.03 or 25.09, or 
even consider testing with the [ccpe/26.03 containers](https://lumi-supercomputer.github.io/LUMI-EasyBuild-docs/c/ccpe/) 
if you are keen on testing if your code still compiles. See also in the section on
software stacks below.
 
For users of AI software, the containers that were provided in the CSC software stack or via 
`/appl/local/containers` will no longer work and users should switch to the LUMI AI Factory containers. 
Though all use compatible ROCm(tm) versions, it is not clear yet if their RCCL plugin will need to be updated.
Users are advised to move to the newer versions of the containers as they will be the ones 
that will receive an equivalent version on the updated system should communication in the 
current containers no longer function properly.


## Software stacks after the update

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
