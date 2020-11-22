# Gestures
**click**: Label currently selected keypoint at the clicked location for the clicked image\
**click keypoint and drag**: Drag keypoint from original location to another location within the image\
**click keypoint and hold**: Allows for special functions like single-marker deletion and weighted triangulation (see hotkeys)

# Hotkeys

## Video navigation
**right**: move forward one frameRate\
**left**: move backward one frameRate\
**up**: increase the frameRate\
**down**: decrease the frameRate\
**f**: move to user-specified frame

## Keypoint skeleton navigation
**pageup**: Set the selectedNode to the first node\
**tab**: shift the selected node by 1\
**shift+tab:** shift the selected node by -1

## Triangulation
**t**: triangulate points in current frame that have been labeled in at least two images and reproject into each image\
**t while keypoint is held**: triangulate point in current frame, weighing the held keypoint heavily in multi-view regression

## Deletion, resetting, and setting labeled status
**r**: reset gui to the first frame and remove Animator restrictions\
**u**: reset the current frame to the initial marker positions\
**backspace**: reset currently held node in single view (first click and hold, then backspace to delete)\
**x**: reset currently held node in all views (first click and hold, then x to delete)\
**l**: set all nodes in the current frame to the labeled state. (Also saves data)

## View control
**z**: Toggle zoom state\
**shift+z**: Toggle pan state\
**v**: Zoom each image to the mean of triangulated points\
**a**: Normalize the aspect ratio for all images

## Saving
**shift+s**: Save the data

## Miscellaneous
**ctrl+c**: copy labels from the current frame to the Label3D clipboard\
**ctrl+v**: paste labels from the Label3D clipboard to the current frame\
**p**: Show 3D animation plot of the triangulated points\
**h**: print help messages for all Animators\
**s**: print synchronization status for all Animators