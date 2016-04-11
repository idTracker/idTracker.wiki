A brief description of what the main functions of idTracker do. Line numbers refer to the original version (first commit in the main branch).

Note that some parts of the code are there to keep compatibility with earlier versions of idTracker, you can ignore them.

idTracker is the main function. The first 350 lines are basically checking the inputs and gathering the parameters. Subfunction panel_identitracking is the one that generates the interface that you see when running the program.

Function [datosegm2videomedio](https://github.com/idTracker/idTracker/tree/master/src/datosegm2videomedio.m) (executed in line 360 of idTracker.m) computes the background

Function [datosegm2segm](https://github.com/idTracker/idTracker/tree/master/src/datosegm2segm.m) (executed in line 385) performs the segmentation of the whole video, and computes the maps of all detected blobs.

Function [solapamiento2trozos](https://github.com/idTracker/idTracker/tree/master/src/solapamiento2trozos.m) (executed in line 423) computes the fragments (as defined in the paper).

Function [datosegm2segm_indiv](https://github.com/idTracker/idTracker/tree/master/src/datosegm2segm_indiv.m) (executed in line 589) classifies all blobs in the video between one-individual blobs and multiple-individual blobs (or noise).

Function [datosegm2intervalosbuenos](https://github.com/idTracker/idTracker/tree/master/src/datosegm2intervalosbuenos.m) (executed in line 646) characterizes the fragments, so that the next step knows which ones can be used to extract the reference images of each individual.

Function [datosegm2referencias](https://github.com/idTracker/idTracker/tree/master/src/datosegm2referencias.m) (executed in line 671) extracts the reference images of each individual.

Function [trozos2mancha2id](https://github.com/idTracker/idTracker/tree/master/src/trozos2mancha2id.m) (executed in line 759) performs the identification of all blobs of the video. This step typically takes about 80% of the time of the whole tracking process.

Function [mancha2id2idtrozos](https://github.com/idTracker/idTracker/tree/master/src/mancha2id2idtrozos.m) (executed in line 789) translates the identifications of individual blobs to identifications of full fragments.

Function [probtrozos2identidades](https://github.com/idTracker/idTracker/tree/master/src/probtrozos2identidades.m) (executed in line 815) assigns the identity of each fragment.

Function [mancha2pez2trayectorias](https://github.com/idTracker/idTracker/tree/master/src/mancha2pez2trayectorias.m) (executed in line 863) builds the trajectories.
