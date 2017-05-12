Welcome to the wiki of the OHBM hackathon 2017! Please post a short description of your projects below. 

# Machine learning tutorial

This project aims at creating an introduction to a real-life machine learning problem in neuroimaging, using nilearn. The current tutorial is here:
https://github.com/KamalakerDadi/Tutorial/tree/master/BrainHack/Paris_2017

The hackpad with a more detailed description of the project, milestones and contributors is here: 
https://hackpad.com/Hacking-101-machine-learning-tutorial-DO7s0E1jIUD

Join the channel #mltutorial on the brainhack slack to follow or join the discussion on this project. 


# Bidirectional jupyter widgets for neuroimaging and statistical visualisation <br>
Katja Heuer & Roberto Toro <br>
This project aims at creating bidirectional jupyter widgets for neuroimaging, bringing your results into a 2D or 3D interactive canvas, and being able to communicate selected data back to your code. <br>

Join our channel #jydgets on the brainhack slack channel :)

# Multivariate analyses and resampling inference for neuroimaging in R (MARINeR) <br>
Jenny Rieck & Derek Beaton <br>
MARINeR is an R-package designed for multivariate analyses with resampling inference testing for neuroimaging data (fMRI; fMRI + behavior; fMRI + structure). All multivariate techniques are based on the singular value decomposition, including PCA, MDS, PLS, and MFA. Resampling strategies will include permutation, bootstrap, and split-half resampling.

Our current repository lives @ https://github.com/derekbeaton/BrainHack_TO_2017 

Join our slack channel #mariner for updates!

# Clowder
***moving neuroscience to the cloud like a herd of cats***
([don't get it?](http://www.dictionary.com/browse/clowder)) <br/>
Greg Kiar <br>
Clowder is a tool which aims to make performing neuroscience computation more accessible, scalable, and portable. Given a set of installable instructions (such as a Docker container/BIDS-App), and a descriptive set of I/O specifications (such as a Boutiques descriptor), Clowder will be able to take any tool and wrap for scalable deployment on the cloud with a single command. Storing data in Amazon's S3 and launching computation through Amazon's Batch, Clowder will enable neuroscientists with limited local computational resources or expertise to process their data in the cloud easily with a variety of tools.

The current repository for this project lives @ https://github.com/gkiar/clowder

The current Dropbox Paper (aka Hackpad) file containing a project description, plan of attack, contributors and more lives @ https://paper.dropbox.com/doc/Clowder-WVCurcGb9jHSZRiUlSILd

Join our slack channel [#clowder](https://brainhack.slack.com/messages/clowder) to get involved!

# DueCredit [https://github.com/duecredit/duecredit](https://github.com/duecredit/duecredit)
Matteo Visconti di Oleggio Castello & Yaroslav O. Halchenko

The goal of DueCredit is to provide a framework to automatically collect references for software and methods used in analyses pipelines, with minimal requirements for the user. DueCredit is already being introduced in Python packages (e.g., PyMVPA, Nipype). We have a series of easily actionable projects within DueCredit that can be completed during the hackathon (see [https://github.com/duecredit/duecredit/issues?q=is%3Aopen+is%3Aissue+label%3Agood-for-hackathon](here)), requiring a range of programming experience levels (from novice to advance pythonistas), and making it a great project to work on during a hackathon.

# [http://cogfusion.org](CogFusion) and [https://github.com/mvdoc/gfusion](gFusion)
Dan Kessler, Matteo Visconti di Oleggio Castello, Sue Kulason, Ami Tsuchida, Luka Ruzic, Robert Welsh, & Jasper van den Bosch

CogFusion aims at creating a recommendation system for NeuroVault using Cognitive Atlas labels. The core algorithm was first applied to discover new similarities between drug and diseases. We started implementing it ([https://github.com/mvdoc/gfusion](https://github.com/mvdoc/gfusion)), but it still needs work as it requires a series of optimizers that are currently not implemented in Python packages. This could be a very good project for more advanced participants who are familiar with numerical computing and optimization, or want to learn more about it. 

# [heudiconv](https://github.com/nipy/heudiconv) "upgrades"
Yaroslav O. Halchenko & Matteo Visconti di Oleggio Castello

We've been recently working on [heudiconv](https://github.com/nipy/heudiconv) to adapt it for our needs at the Dartmouth Brain Imaging Center. Heudiconv converts DICOMs into NIFTIs using configurable heuristics, and we adopted it to automatically convert the DICOMs from our scanner into BIDS format, in order to facilitate the use of BIDS apps and later sharing of datasets both within and outside our department. The main goal of this project would be to exploit the presence of the main developers at the hackathon (Satra Ghosh, Michael Hanke, Yarik, et al.) to introduce clean changes to the master branch that can be used by other sites, for example the monitoring tool we created to automatically convert DICOMs, or the numerous customizations (...breaking the API...) we added (see https://github.com/dartmouth-pbs/heudiconv/tree/enh-dbic2)

# AFNI interfaces in Nipype
Matteo Visconti di Oleggio Castello

In our lab we mostly use AFNI, but  not all interfaces are implemented in Nipype, in particular 3dDeconvolve and 3dREMLfit. The specific goal of this project would be to implement them into Nipype with testing coverage. This would be a small but useful project for the neuroscience community.
