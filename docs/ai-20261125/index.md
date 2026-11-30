# Moving your AI training jobs to LUMI workshop - Riga, November 25-26, 2026

!!! Note
    If you are looking for course materials in advance of the course, check the pages of the 
    [previous edition in June 2026](../ai-20261125/index.md)
    which was the first edition of this training based on the 
    [LUMI AI Factory containers](https://docs.lumi-supercomputer.eu/laif/software/ai-environment/).

## Course organisation

-   Location: [University of Latvia, Kalpaka bulvāris 4, Rīga, LV-1050, Latvia](https://maps.app.goo.gl/1CV7ok2RnX824kcZA). 
    Second floor, room 218 ( named also Sapere Auda)

-   [Schedule](schedule.md)

-   [HedgeDoc for questions](https://siili.rahtiapp.fi/Moving-AI-training-to-LUMI-Nov2026?both)
   
    Questions with longer-term relevance have been incorporated into the pages linked below.
    This HedgeDoc document will not be monitored anymore for further questions after the course.
    The link will likely die over time.

<!--
-   [Zoom link](https://cscfi.zoom.us/j/65207108811?pwd=Mm8wZGUyNW1DQzdwL0hSY1VIMDBLQT09) 
    <br/>Meeting ID: 652 0710 8811
    <br/>Passcode: 530739

-   There are three Slurm reservations for the course. One for each day:

    -   First day: `AI_workshop_Day1` (on the `small-g` Slurm partition),
        valid 9am-5pm EET.
    -   Second day: `AI_workshop_Day2_fullnodes` (on the `standard-g` Slurm partition)
        for the morning, 9am-12:30pm EET.
    -   Second day: `AI_workshop_Day2_small` (on the `small-g` Slurm partition) 
        for work in the afternoon, 1pm till 4:30pm EET.

    Project with the compute resources: `project_465003393`.
    These resources are limited and should only be used for the exercises during
    the course and not for your own work.
-->
-   [Something for the night](night.md)

<!--
ReservationName=AI_workshop_Day1 StartTime=2026-11-25T09:00:00 EndTime=2026-11-25T17:00:00 Duration=08:00:00
   Nodes=nid[005049,005078,005088,005095,005111,007863,007899,007902,007918,007920] NodeCnt=10 CoreCnt=640 Features=(null) PartitionName=small-g Flags=
   TRES=cpu=1280
   Users=(null) Groups=(null) Accounts=project_465003393 Licenses=(null) State=INACTIVE BurstBuffer=(null)
   MaxStartDelay=(null)

ReservationName=AI_workshop_Day2_small StartTime=2026-11-26T13:00:00 EndTime=2026-11-26T16:30:00 Duration=03:30:00
   Nodes=nid[005049,005078,005088,005095,005111,007863,007899,007902,007918,007920] NodeCnt=10 CoreCnt=640 Features=(null) PartitionName=small-g Flags=
   TRES=cpu=1280
   Users=(null) Groups=(null) Accounts=project_465003393 Licenses=(null) State=INACTIVE BurstBuffer=(null)
   MaxStartDelay=(null)

ReservationName=AI_workshop_Day2_fullnodes StartTime=2026-11-26T09:00:00 EndTime=2026-11-26T12:30:00 Duration=03:30:00
   Nodes=nid[005605-005607,006832-006840,007343-007350] NodeCnt=20 CoreCnt=1280 Features=(null) PartitionName=standard-g Flags=
   TRES=cpu=2560
   Users=(null) Groups=(null) Accounts=project_465003393 Licenses=(null) State=INACTIVE BurstBuffer=(null)
   MaxStartDelay=(null)
-->

## Setting up for the exercises

### During the course

Not relevant anymore as the course has ended.

<!--
More information will follow at the start of the course.

If you have an active project on LUMI, you should be able to make the exercises in that project
(i.e., store the files in your own project, but use the course project for running).
That way you're guaranteed access to your work for the duration of your project.
To reduce the waiting time during the workshop, use the SLURM reservations we provide (see above)
and the course project for running.

You can find all exercises on our [AI workshop GitHub page](https://github.com/Lumi-supercomputer/Getting_Started_with_AI_workshop)
-->

### After the termination of the course project

<!-- More information will follow after the course. -->

Setting up for the exercises is a bit more elaborate now.

The exercises as they were during the course are 
[available as the tag `ai-20261125` in the GitHub repository](https://github.com/Lumi-supercomputer/Getting_Started_with_AI_workshop/tree/ai-20261125). Whereas the repository could simply 
be cloned during the course, now you have to either:

-   Download the content of the repository as 
    a [tar file](https://462000265.lumidata.eu/ai-20261125/files/ai-20261125-Getting_Started_with_AI_workshop.tar)
    or [bzip2-compressed tar file](https://462000265.lumidata.eu/ai-20261125/files/ai-20261125-Getting_Started_with_AI_workshop.tar.bz2)
    or [from the GitHub release](https://github.com/Lumi-supercomputer/Getting_Started_with_AI_workshop/releases/tag/ai-20261125)
    where you have a choice of formats,

-   or clone the repository and then check out the tag `ai-20261125`:

    ```
    git clone https://github.com/Lumi-supercomputer/Getting_Started_with_AI_workshop.git
    cd Getting_Started_with_AI_workshop
    git checkout ai-20261125
    ```

Note also that any reference to a reservation in Slurm has to be removed, and any reference to the
course project `project_465003393` has to be replaced to one of a valid project on LUMI (and one with
GPU hours).

The exercises were thoroughly tested at the time of the course. LUMI is an evolving supercomputer though,
so it is expected that some exercises may fail over time, and modules that need to be loaded, will also
change as at every update we have to drop some versions of the `LUMI` module as the programming environment
is no longer functional. Likewise it is expected that at some point the ROCm driver on the system may
become incompatible with the ROCm versions used in the containers for the course.


## Course materials

<!-- Course materials will be made available during the course. -->

<!-- Course materials may be further updated during and shortly after the course. -->

**Note:** Some links in the table below will remain invalid until after the course when all
materials are uploaded, or may still show an older version of the talk.

| Presentation | Slides | recording |
|:-------------|:-------|:----------|
| [Welcome and course introduction](extra_00_Course_Introduction.md) | [slides](https://462000265.lumidata.eu/ai-20261125/files/LUMI-ai-20261125-00-Course_Introduction.pdf) | [video](extra_00_Course_Introduction.md) |
| [Introduction to LUMI](extra_01_Introduction.md) | [slides](https://462000265.lumidata.eu/ai-20261125/files/LUMI-ai-20261125-01-Lumi_intro.pdf) | [video](extra_01_Introduction.md) |
| [Using the LUMI web-interface](extra_02_Webinterface.md) | [slides](https://462000265.lumidata.eu/ai-20261125/files/LUMI-ai-20261125-02-Using_LUMI_web_UI.pdf) | [video](extra_02_Webinterface.md) |
| [Hands-on: Run a simple PyTorch example notebook](E02_Webinterface.md) | / | [video](E02_Webinterface.md) |
| [Your first AI training job on LUMI](extra_03_FirstJob.md) | [slides](https://462000265.lumidata.eu/ai-20261125/files/LUMI-ai-20261125-03-First_AI_job.pdf) | [video](extra_03_FirstJob.md) |
| [Hands-on: Run a simple single-GPU PyTorch AI training job](E03_FirstJob.md) | / | [video](E03_FirstJob.md) |
| [Understanding GPU activity & checking jobs](extra_04_CheckingGPU.md) | [slides](https://462000265.lumidata.eu/ai-20261125/files/LUMI-ai-20261125-04-Understanding_GPU_activity.pdf) | [video](extra_04_CheckingGPU.md) |
| [Hands-on: Checking GPU usage interactively using rocm-smi](E04_CheckingGPU.md) | / | [video](E04_CheckingGPU.md) |
| [Running containers on LUMI](extra_05_RunningContainers.md) | [slides](https://462000265.lumidata.eu/ai-20261125/files/LUMI-ai-20261125-05-Running_containers_on_LUMI.pdf) | [video](extra_05_RunningContainers.md) |
| [Hands-on: Pull and run a container](E05_RunningContainers.md) | / | / |
| [Building containers from Conda/pip environments](extra_06_BuildingContainers.md) | [slides](https://462000265.lumidata.eu/ai-20261125/files/LUMI-ai-20261125-06-Building_containers_from_conda_pip_environments.pdf) | [video](extra_06_BuildingContainers.md) |
| [Hands-on: Creating a conda environment file and building a container using cotainr](E06_BuildingContainers.md) | / | [video](E06_BuildingContainers.md) |
| [Extending containers with virtual environments for faster testing](extra_07_VirtualEnvironments.md) | [slides](https://462000265.lumidata.eu/ai-20261125/files/LUMI-ai-20261125-07-Extending_containers.pdf) | [video](extra_07_VirtualEnvironments.md) |
| [Scaling AI training to multiple GPUs](extra_08_MultipleGPUs.md) | [slides](https://462000265.lumidata.eu/ai-20261125/files/LUMI-ai-20261125-08-Scaling_multiple_GPUs.pdf) | [video](extra_08_MultipleGPUs.md) |
| [Hands-on: Converting the PyTorch single GPU AI training job to use all GPUs in a single node via DDP](E08_MultipleGPUs.md) | / | [video](E08_MultipleGPUs.md) |
| [Extreme scale AI](extra_09_ExtremeScale.md) | [slides](https://462000265.lumidata.eu/ai-20261125/files/LUMI-ai-20261125-09-Extreme_scale_AI.pdf) | [video](extra_09_ExtremeScale.md) |
| [Hands-on: Extreme scale AI](E09_ExtremeScale.md) | / | [video](E09_ExtremeScale.md) |
| [Loading training data on LUMI](extra_10_TrainingData.md) | [slides](https://462000265.lumidata.eu/ai-20261125/files/LUMI-ai-20261125-10-Training_Data_on_LUMI.pdf) | [video](extra_10_TrainingData.md) |
| [Coupling machine learning with HPC simulation](extra_11_Coupling.md) | [slides](https://462000265.lumidata.eu/ai-20261125/files/LUMI-ai-20261125-11-Coupling_Simulation_and_AI.pdf) | [video](extra_11_Coupling.md) |
| [Hands-on: Advancing your project and general Q&A](E12_Project_and_QA.md)| / | / |
<!--
-->


## Web links

-   LUMI documentation

    -   [Main documentation](https://docs.lumi-supercomputer.eu/)

    -   [LUMI AI Factory documentation as part of the main LUMI documentation](https://docs.lumi-supercomputer.eu/laif/)

    -   [Shortcut to the LUMI Software Library](https://lumi-supercomputer.github.io/LUMI-EasyBuild-docs/)

    -   [LUMI AI guide](https://github.com/Lumi-supercomputer/LUMI-AI-Guide)

    -   [Main LUMI web page](https://lumi-supercomputer.eu/)
  
    -   [Main LUMI AI Factory web page](https://lumi-ai-factory.eu/)


## Acknowledgement

This course is supported by the Latvian National Partnership Plan for PRACE (Project No. 1.1.1.5/3/24/I/004)

In addition, this workshop has received funding from the LUMI AI Factory Service Center, 
which is funded jointly by the EuroHPC Joint Undertaking under Grant Agreement 101234208 
and the Participating States FI, CZ, DK, EE, NO, PL.
