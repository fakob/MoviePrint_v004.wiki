## WIP

Welcome to the MoviePrint_v004 wiki!

### There are 2 types of MoviePrints
* Interval based (default)
for quickly selecting a couple of nice frames
* Shot based
for a more accurate representation of your movie.

### Interval based (default)
* Frames are chosen based on a standard interval
* The interval is only used initially. After that you are free to add and hide thumbs wherever you like and also rearrange them at will.
### Shot based
* An algorithm detects the shots of the movie (simple shot segmentation through luminance/saturation mean difference)
* The middle frame of each detected shot is grabbed
* The number of thumbs represents the number of detected shots
* When you create a shot based MoviePrint of a movie for the first time, the movie gets scanned. This can take some time. The speed depends both on the length and the resolution of the movie.
* Use the cut/merge mode in the player view to manually improve the segmentation
* Use the change thumb mode in the player view to choose a different frame for the thumb

Of course switching between grid and timeline view is possible for both types. But only the shot based type has the notion of shots which makes the timeline view more valuable for this type.
