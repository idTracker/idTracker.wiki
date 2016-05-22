## datosegm

This variable lives in the file datosegm.mat. It contains the basic information about where each piece of information is stored, so that idTracker can locate the different files. 

It is a one-dimensional structure, with the following fields:

**directorio** is the folder where idTracker will save all its stuff. By default, it is a subfolder called 'segm' in the same folder as the video.

**directorio_videos** is the folder where the video files are.

**raizarchivo_videos** is the name of the video files, minus the number at the end (if this number exists, when we have more than one video file).

**extension** is the extension of the video files

**MatlabVersion** is the version of Matlab where idTracker is running (or of the Matlab Compiler Runtime, if idTracker is compiled)

**obj** is a cell with as many elements as video files. Each element contains an object created by VideoReader that points to the corresponding video file

**framerate** is a vector with as many elements as video files. It contains the framerates

**frame2archivovideo** is the same as frame2archivo (see below), but for the video files instead of the "segm" files.

**archivovideo2frame** is the same as archivo2frame (see below), but for the video files instead of the "segm" files.

**frame2archivo** This is a matrix with dimensions number_of_framesx2. For each frame of the video, the first element indicates the "segm" file that contains the information of that frame. The second element indicates what frame inside the "segm" file contains this information (each "segm" file contains the info of about 500 frames). So for example, if we want the information about frame 17000, we will want to load the "segm" file with number frame2archivo(17000,1). Within the variable that gets loaded, we want the element variable(frame2archivo(17000,2)).

**archivo2frame** This is a matrix with dimensions number_of_segm_filesxnumber_of_frames_inside_each_segm_file. It does the opposite work than frame2archivo: the element
 
**tam** is the size of each frame, in pixels [height width]

**raizarchivo** is mostly obsolete

**reutiliza** is a structure that tells idTracker what steps must be repeated even if there is information from a previous run, and which ones can be reused. Reusing of old information works patchily.

**n_peces** is the number of individuals in the video (provided by the user)

**umbral** is the intensity threshold for the segmentation

**roi** contains information about the region of interest. Partially obsolete

**cambiacontraste** is a logical scalar. If true, contrast is inverted (to track light objects on dark background)

**primerframe_intervalosbuenos** is the first frame that can be used to collect reference images (this is used when the video has something strange at the beginning).

**interval** is a two-element vector indicating the interval of video that will be tracked [first_frame last_frame].

**nframes_refs** indicates the maximum number of reference frames that idTracker will try to gather from the video.

**ratio_bwdist** is related to the resegmentation step.

**reduceresol** is the number in "Resolution reduction" box in the interface

**n_procesadores** is the number of processors that idTracker will use

**umbral_npixels** is the "minimum size" that the user specifies for the blobs.

**limpiamierda** tells idTracker whether to use background removal. If 1, it will remove background. If 0, it will not.

**refsantiguas** is mostly obsolete

**mascara_intensmed**

**version** is the version of idTracker (it is a date). Not necessarily accurate, because we often forget to update it in the code.

**version_numero** is the version of idTracker in number format. Even less accurate than the one in date format.

**ordenata** is the name on the computer where idTracker is running

**guarda_menorescell** tells idTracker whether to save some intermediate information during identification. By default is 0, so idTracker will not save it.

**max_framesportrozo** is the maximum number of frames that idTracker will try to identify in each fragment.

**max_manchas** is a structure that contains the maximum number of blobs that idTracker allows in a single frame. If a frame contains too many blobs, they will be cut to the maximum (or the whole frame is discarded, I don't remember). It contains two fields, "relativo" and "absoluto". That's because the maximum number is defined both as the number of individuals + absoluto, and the number of individuals * relativo (the smallest of the two; or the largest, I don't remember; I don't even remember if this is exactly like this, but it cannot be much different).

**encriptar** is obsolete

**progreso** is a structure that keeps track of what steps of the tracking are already finished. This works erratically.

**estilopixelsmierda** I think this controlled what type of background subtraction is used. It is obsolete (I think).

**trueno** Mostly obsolete, this field tells idTracker if we are running part of the process in a remote cluster. But to use it, one needs additional functions that are not in the main release (and that are not easy to use).

**mascara** is a matrix with the same size as the frames. It indicates the region of interest. Pixels where mascara=1 are inside the region of interest. Pixels where mascara=0 are outside.

**borde** is a matrix with the same size as the frames. It indicates the pixels that are inside the region of interest, but at its edge.

**saltatodo** tells idTracker to jump all processing. It is used when the user presses "save and exit"

**solohastareferencias** tells idTracker to process only until the references are created (when value is 1; if 0, idTracker runs all the way)

**tiempos** Saves the start and end date of each process within idTracker. Date is saved in Matlab's datenum format.

**blancoynegro** If 1, it means the video is grayscale. If 0, it is color (I think).

**umbral_npixelsmax** is the maximum number of pixel a blob can have. Bigger blobs are not considered.

**siemprerefs**

**n_procesadores_real**

**videomedio** is the background, computed by averaging frames along the whole video.

**videomedio_cuentaframes**

**pixelsmierda** is a logical matrix with the same size as the frames. Pixels with value 1 are those with a background object that is confused with the individuals, and are removed from the blobs.

**dist_max_mapas**

**n_manchas** is a vector with as many elements as frames. It contains the number of blobs in each frame.

**videosbuenos**

**tam_mapas** is the size of the fingerprints

**mapamedio**

**indvalidos** is a logical matrix with the same size as the fingerprints. It indicates what elements of the fingerprints are used at least once in the whole video. Elements that are never used are excluded from the identification step, to save time.

**umbral_errorindiv**

## mancha2something (mancha2pez, mancha2id, etc.)

All these variables have dimensions number_of_frames x number_of_blobs_max x M, where number_of_blobs_max is the maximum number of blobs in any frame and M can be any number (most times M=1 or 2). So 