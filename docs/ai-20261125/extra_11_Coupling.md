# Coupling machine learning with HPC simulation

*Presenter:* Harvey Richardson(HPE)
<br/>*Co-author:*  Andrew Shao (HPE)

<!-- A video recording will follow. -->

<video src="https://462000265.lumidata.eu/ai-20261125/recordings/LUMI-ai-20261125-11_Coupling.mp4" controls="controls"></video>


## Extra materials

<!-- More materials will become available during and shortly after the course. -->

-   [Presentation slides](https://462000265.lumidata.eu/ai-20261125/files/LUMI-ai-20261125-11-Coupling_Simulation_and_AI.pdf)

-   [LUMI User Coffee Break seminar on SmartSim](https://lumi-supercomputer.github.io/LUMI-training-materials/User-Coffee-Breaks/20250924-user-coffee-break-SmartSim/)

-   [Recent LUMI SmartSim training](../smartsim-20260331/index.md)

-   References from the slides:

    -   [RHAPSODY Examples](https://github.com/radical-cybertools/rhapsody/tree/main/examples)

    -   Language Interoperability
   
        -   [f2py and fmodpy intro](https://www.matecdev.com/posts/fortran-in-python.html)

        -   [forpy](https://github.com/ylikx/forpy)

        -   [pybind11](https://github.com/pybind/pybind11)

        -   Talk: "Reducing the overhead of coupling machine learning models between Python and Fortran"
            [YouTube video](https://www.youtube.com/watch?v=Ei6H_BoQ7g4)
            and [slides](https://jackatkinson.net/slides/RSECon23)

    -   Interoperability at framework level:

        -   FTorch: Torch inference library for Fortran on
            [GitHub](https://github.com/Cambridge-ICCS/FTorch)

        -   Fortran Keras Bridge, tensorflow but not very active
            on [GitHub](https://github.com/scientific-computing/FKB)
            and [paper on arXiv](https://arxiv.org/abs/2004.10652)

    -   CrayLabs SmartSim:

        -   [CrayLabs SmartSim on GitHub](https://github.com/CrayLabs/SmartSim)

        -   [SmartSim Example Zoo on GitHub](https://github.com/CrayLabs/SmartSim-Zoo)

        -   [Archer2 webinar "Exploring new computations frontiers with SmartSim"](https://www.archer2.ac.uk/training/courses/241024-smartsim-vt/)

    -   RHAPSODY

        -   [Radical Labs RHAPSODY project](https://radical-cybertools.github.io/rhapsody/)

        -   [RHAPSODY Examples](https://github.com/radical-cybertools/rhapsody/tree/main/examples)

        -   [Aymen Alsaadi et al., "RHAPSODY: Execution of Hybrid AI-HPC Workflows at Scale" (ISC paper)](https://ieeexplore.ieee.org/document/11520484)

        -   [Radex Documentation](https://radical-cybertools.github.io/radex/)

        -   [Radex Example](https://github.com/radical-cybertools/radex/blob/64cba68d1952c79ebb502e9134686161642bd23b/example/rhapsody-exchange/dragon/driver.py)

        -   [“Building Hybrid HPC/AI workflows using RHAPSODY, radex, and DragonHPC”, ARCHER2 Webinar](https://www.archer2.ac.uk/training/courses/261111-hpe-coe-hybrid-vt/)

    -   Examples

        -   [AI and Weather Forcasting at ECMWF](https://physicsworld.com/a/european-centre-celebrates-50-years-at-the-forefront-of-weather-forecasting/)

        -   Using SmartSim in MOM6 for turbulence modeling:
            [Partee et al. [2022]: Using Machine Learning at scale in numerical simulations with SmartSim: An application to ocean climate modeling](https://doi.org/10.1016/j.jocs.2022.101707)

        -   [Andrew Mole et al. [2025]: Reinforcement Learning Increases Wind Farm Power Production by Enabling Closed-Loop Collaborative Control](https://arxiv.org/abs/2506.20554)

        -   Co-development of a SmartSim module for OpenFOAM

            -   [Maric et al., Combining machine learning with computation fluid dynamics using OpenFOAM and SmartSim.](https://link.springer.com/article/10.1007/s11012-024-01797-z)

            -   [openfoam-smartsim on GitHub](https://github.com/OFDataCommittee/openfoam-smartsim)

        -   Examples from Density Functional Theory

            -   [Pure non-local machine-learned density functional theory for electron correlation](https://www.nature.com/articles/s41467-020-20471-y#citeas)

            -   [Large-Scale Materials Modeling at Quantum Accuracy](https://dl.acm.org/doi/10.1145/3581784.3627037)

        -   DeepDriveMD example of selecting "promising" protein folding solutions from an ensemble

            -   Paper [DeepDriveMD: Deep-Learning Driven Adaptive Molecular Simulations for Protein Folding](https://arxiv.org/pdf/1909.07817.pdf)

        -   Nobel Prize in Chemistry 2024 for protein folding using Alphafold and other tools

            -   [Nobel press release](https://www.nobelprize.org/prizes/chemistry/2024/press-release/)
                and [additional technical document 1](https://www.nobelprize.org/uploads/2024/11/popular-chemistryprize2024.pdf) 
                and [additional technical document 2](https://www.nobelprize.org/uploads/2024/10/advanced-chemistryprize2024.pdf)


## Q&A

/
