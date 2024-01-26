Create a new interactive GUI for image reconstruction, to replace the current CASA6 viewer.
Design a standalone front-end package that is usable with a backend application that implements the building blocks of image reconstruction, to allow usage with current CASA6, future ngCASA, or any experimental set of methods that can implement the backend (as per the API specified by the front-end). 

# Milestones

### [Beta 2 Release](https://github.com/casangi/casagui/milestone/4)
**Date** : Jul 2024.

**Features** : Focus on GUI usability, performance tests/optimization, automask+multifield features, remote operation usage mode

### [Beta 1 Release](https://github.com/casangi/casagui/milestone/1) 
**Date :**  **Jan 2024** 

**Features**:  Iteration control and feedback, imaging and deconvolution options, interpretability of convergence health, improved GUI layout and usability.

### [Alpha Release](https://github.com/casangi/casagui/milestone/3) 
* March 2023 
* Basic iteration control, convergence plots, mask-editing and interactive controls.

### [First Look Release](https://github.com/casangi/casagui/milestone/2)
* Nov 2022
* Technology prototype using casa6 methods in the backend and bokeh in a browser as a front end. 

# Instructions for Users/Testers

## **Startup**
* Pick a tarball (or wheels) from CAS-14184  ( >= dev14 ) : https://open-bamboo.nrao.edu/browse/CASA-CDBC93-15/artifact

`Pip install casagui ( >= 0.3.44 )`

`export BROWSER=/opt/local/bin/firefox`

`$BROWSER > /dev/null 2>&1 &`

* Example : 

`from casagui.apps import run_iclean`

`run_iclean( vis=ms_path, imagename=img,imsize=512, cell='12.0arcsec',specmode='cube', interpolation='nearest',nchan=5, start='1.0GHz',width='0.2GHz', pblimit=-1e-05,deconvolver='hogbom', threshold='0.001Jy',niter=50, cycleniter=10, cyclefactor=3, scales=[0,3,10] )`

## Feedback Requested
* Are you able to control deconvolution iterations predictably (with masks), for all the supported imaging modes ? 
* Are status and error messages easy to interpret ? 
* How well do the convergence plots replace information from the logs ? 

Please add your feedback to [this document](https://docs.google.com/document/d/1VSUyKl5BlbcBV3uIYdE4xY72ochfPFXPc978GtMSBNw/edit?usp=sharing). Feedback includes bug reports, areas that are not easy to interpret, feature requests, and suggestions for the GUI (and its usability) that are not already listed below.


# **Feature List**
The following are features intended to be supported by the new Interactive Clean GUI. Items not yet implemented are indicated with ${\textsf{\color{red}red text}}$. The Milestones above indicate focus areas for each release. 

The required feature list is derived/updated from [CASR-681](https://open-jira.nrao.edu/browse/CASR-681) and periodically updated based on  [testing feedback](https://docs.google.com/document/d/1VSUyKl5BlbcBV3uIYdE4xY72ochfPFXPc978GtMSBNw/edit?usp=sharing).  [Casagui docs](https://casagui.readthedocs.io/en/latest/) contain information about the design of the front-end and back-end applications. 


## Imaging and Deconvolution
* Gridding and Imaging options (those available with task_tclean) : gridders = standard, mosaic, wproject, awproject, ${\textsf{\color{red}awp2,awphpg}}$.
* Deconvolution options (those available with task_deconvolve) :  deconvolvers = hogbom, clark, multiscale, mtmfs, ${\textsf{\color{red}awp2,awphpg}}$
* Imaging modes : Spectral Cubes, Multiple Stokes Planes, Single Images and [ $\textsf{\color{red}Images with outlier fields}$ ]. specmodes = cube, mfs, cubesource, cubedata, ${\textsf{\color{red}mtmfsviacube}}$.

## Iteration Control  
* Synchronous interaction options made available in-between major and minor cycle boundaries. At the end of each major cycle, pause and display the .residual image with a contour/shade overlay of the current .mask - image. This would allow a user to interactively draw/edit a mask and edit iteration control parameters before continuing. Offer controls for proceeding for one set of minor/major cycle, continue until the end, or stop/restore/exit. If 'continue until convergence', allow a 'stop' option to pause at the next major-minor cycle boundary. This would allow a user to watch the convergence profile evolve for a few major cycles, but choose to intervene after some time.
* Display current values of iteration control parameters, allow the user to edit them, and send the edited values to the backend when the user presses one of the “controls” options above. Basic GUI controls include niter, nmajor, cycleniter, threshold, cyclefactor, [ $\textsf{\color{red}nsigma}$ ], etc).  Some parameters are auto-updated at the end of each set of minor cycle iterations, and this is to be updated on the GUI as well. 
* Follow global stopping criteria as implemented by a has_converged() backend-method. 


## Creating masks
* Drawing masks by hand (shapes, lasso, etc) separately per channel/stokes/ [ $\textsf{\color{red} image field}$ ],  extending them across channel/stokes/[ $\textsf{\color{red} image field}$ ] and the ability to copy and paste masks from one plane to another. 
* Be able to start from an existing tclean mask on disk (image with ones and zeroes)
* Include automasking to grow a mask across major cycles, both with parameters used at startup, [ $\textsf{\color{red}and by allowing automask-parameter editing via the GUI.}$ ]

    
## Diagnostic Plots/Stats
* Illustrate convergence history via plots of peak residual (within the deconvolution mask) and model flux against iteration count, separately per channel/stokes/image_field plane, and with the ability to navigate between channel/stokes/image_field planes. It is intended to replace the very verbose text that currently goes to the casa logger, especially for many-channel cubes.
* On the convergence plot, display useful diagnostic information per minorcycle set : cyclethreshold, minor-cycle exit criterion. 
* Show a spectrum plot at the cursor location. 
* Show statistics for the currently displayed image plane : rms, peak (within mask), number of pixels in the mask, etc. Mask-based statistics should update when the mask on the current plane is edited. 
* [ $\textsf{\color{red} Display units of quantities listed in the cursor display and convergence plots. Include pixel amplitude and mask value in the cursor display.}$ ]


## Return Values
* Saving & playback : A way to record/save the iteration control history of the interactive run. A way to recreate an interactive run, in a script [ $\textsf{\color{red}(including a record of interactive mask edits)}$ ]. 
* Final return dictionary : A single consolidated return dictionary containing information used to make the combined convergence plots. 


## Usage Modes
* Start InteractiveClean in a local python session and connect to a GUI in a browser. 
* [ $\textsf{\color{red}Run InteractiveClean in a Jupyter notebook.}$ ]
* [ $\textsf{\color{red}Start the InteractiveClean backend in a remote process, but connect to it from a local GUI (local browser or notebook).}$ ]
* [ $\textsf{\color{red}A standalone application (electron?).}$ ]

## Performance
* [ $\textsf{\color{red}Test and enable real-time usability is important for image sizes up to ~16k pixels on a side.}$ ]  
* Full image cubes may have 1000s of channels, but interactive mask drawing might be restricted to only a subset. So it is important to be able to see a spectral summary to pick useful channel ranges, and navigate quickly to them.


## Front-end GUI usability
* Where possible, preserve similarity with CARTA look-and-feel, as users will interact with both GUIs interchangeably during data analysis. GUI elements that would benefit from such similarity include colormap and colorscale adjusters, spectrum display, statistics display, pan/zoom, common icons) 
* [ $\textsf{\color{red}Meet basic accessibility standards (font size up to 200%, keyboard navigation, compatibility with color controls, etc). Reference : https://aally.app/en/blog/test-the-accessibility-of-your-website-color-and-contrast/}$ ]
* [ $\textsf{\color{red}Consider usability without a keyboard (e.g. from a touchscreen only) especially for remote use via a browser.}$ ] 
* [ $\textsf{\color{red}Consider ease of use of keyboard+mouse controls (e.g. all keyboard controls to be on the left (or right) side of the keyboard, so that the other hand can only operate the mouse).}$ ] 


# Extra Ideas from the CASR and user-feedback. 
Additional feature requests are noted below, along with improvements based on testing feedback. 
These are currently not included in the product definition or github issues. Then can be added to the product list and/or as github issues after some design analysis and decisions of whether or not they are to be supported. 

* 1 - Guide for mask drawing : The ability to load a comparison image in world coordinates, as a guide for drawing a mask.  
* 2 - Another automask algorithm : A level-based mask drawing where a mouse-move event is linked with a contour drawn at the level of the pixel intensity at the location of the mouse.  
* 3 - Mask drawing application : Automasking or interactive/comparative mask drawing should also be usable as part of a separate “makemask” application that is not tied to interactive clean.
* 4 - Calculate moment maps for cube (useful to compress a lot of scientifically relevant information in a cube).
* 5 - Convergence plots (or stats) : Region-based statistics ? Maybe 'within the deconvolution mask' should suffice. 
* 6 - Convergence plots : Toggle for linear vs log y-scale. 
* 7 - Feedback to the user upon startup, that the initial major cycle is in progress. 
* 8 - A 'tape-deck' style channel selector is easier to use than (and preferred over) a slider.  Place channel and stokes switching controls close together. 
* 9 - Mask drawing for some basic shapes - circle or freehand, in addition to the lasso.
* 10 - Layout scaling options : Set a min width for the display, with scroll bars ?
* 11 - Sort colormap names
* 12 - GUI colormap : minmax autoscaling vs global user-set values.  Proposal is to match CARTA convention. 
* 13 - Convention choice for ‘peak res within or outside mask’ needs to be clarified/cleaned-up. 
* 14 - Ability to navigate and explore images while __next__ is running : Ask if this is a significant usage mode.  
* 15 - Code : Remove the duplicate _gclean from casagui
* 16 - Allow navigation across convergence plots and image planes, while the next set of iterations is running.
