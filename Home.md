Work in progress

### Minimum requirements
* MacOS 10.11.6 and later | Tested on MacOS 10.11.6
* Windows 7 and later | Tested on Windows 10

MoviePrint 0.2.14 and up:
A [CPU with AVX support](https://en.wikipedia.org/wiki/Advanced_Vector_Extensions#CPUs_with_AVX) is required.
This is due to the introduction of face detection using a machine learning framework called tensorflow.

**Note for MacBook M1 processor:** Due to a Rosetta 2 crash only [MoviePrint 0.2.12](https://github.com/fakob/MoviePrint_v004/releases/tag/0.2.12) and below are supported.

### Known issues
See [known issues](https://github.com/fakob/MoviePrint_v004/wiki/Known-issues) wiki page

# What is MoviePrint
MoviePrint is a tool to create screenshots (MoviePrints) of entire movies in an instant.

[![](http://img.youtube.com/vi/vRklHN0A2YU/0.jpg)](http://www.youtube.com/watch?v=vRklHN0A2YU "An introduction to using MoviePrint")

## What is a MoviePrint?
A MoviePrint is an image made out of screenshots of a movie. It helps you present, analyse or remember movies with the help of a single image.
* If you have lots of movies and try to keep an overview, 
* Or you want to get a feel of a movie, its color or pace, 
* Or you want to include some moods of movies in a presentation. 
In all these cases MoviePrints are helpful.

# Get started
1. Drag in one or more movies
  * The first movie is automatically displayed as a MoviePrint, where frames from the movie are captured in a regular interval
2. Customise the look
  * Basic settings
    * Open the settings menu
    * Change the column and row count and click Apply
      * NOTE: If you only want to change the column count while keeping exactly these captured frames, you can unselect Change thumb count.
    * Change margin and other options
    * Change output path size and format
  * Thumb specific
    * Change the in- and outpoint for the movie via the IN and OUT buttons
      * NOTE: Setting In and Outpoints will change all thumbs. So it is best to do that before you manipulate the individual thumbs.
    * Change the frame of every single thumb via the scrub button <|> (click and drag)
    * Add thumbs before or after via the + button
    * Hide the thumbs via the HIDE button
    * Move the thumbs around via drag and drop
3. Save the MoviePrint
  * or save all MoviePrints via the arrow to the right of the Save MoviePrint button

# Basic documentation
## Movie list
* The movie list shows all added movies
* Add one or more movies to the list via drag and drop or the `Add movies` button
* Clear the movie list via the overflow menu in the header `Clear Movie list`
* Import a MoviePrint
  * Restore a MoviePrint by importing a previously exported JSON or PNG with embedded data. In case the movie location has been changed, use Replace Movie to point to the new location. -> See Export

### Movie item
* Each movie shows a thumbnail and some information
* Each movie can contain one or more MoviePrints
* Remove the movie from the list via the overflow menu of the movie `Remove from list`
* Add a MoviePrint to a movie via the overflow menu `Add MoviePrint` -> See _Types of MoviePrints_

### MoviePrint item
* Toggle between `Grid view` and `Timeline view` via the overflow menu of the MoviePrint
* Duplicate a MoviePrint via the overflow menu of the MoviePrint `Duplicate`
* Export the MoviePrint as a JSON file via the overflow menu of the MoviePrint `Export`
  - This file stores
    * Path of the movie
    * Frame numbers of the visible chosen frames
    * Column count
  * This lets you restore a MoviePrint at a later time via `Import MoviePrint`
* Remove a MoviePrint via the overflow menu of the MoviePrint `Remove`

## Settings menu


## Embed data when saving a MoviePrint (PNG only)
File path, column count and the selected frame numbers are embedded into the PNG file. This lets you restore a MoviePrint at a later time via Import MoviePrint. Embedding the data is activated by default. This can be changed in the settings menu.

## Types of MoviePrints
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

[![](http://img.youtube.com/vi/m4DOop9DiPQ/0.jpg)](http://www.youtube.com/watch?v=m4DOop9DiPQ "The 2 types of MoviePrints explained")

# Keyboard shortcuts
* General
  * 1 - Show/Hide Movie list
  * 2 - Show/Hide Player view
  * 3 - Show/Hide Settings
  * A - Add Movies
  * F - Show/Hide shot detection chart
  * G - Toggle between grid view and timeline view
  * M - Save MoviePrint
  * S - Add MoviePrint (shot detection based)
* For player view
  * SPACE - Toggle between Cut/Merge and Change thumb mode
  * SHIFT + Arrow left/right - Move 1 frame back/forward
  * Arrow left/right - Move 10 frames back/forward
  * ALT + Arrow left/right - Move 100 frames back/forward
  * For Cut/Merge mode
    * SHIFT + ALT + Arrow left/right - Jump to previous/next cut
    * ENTER - Cut/Merge shot(s)
  * For Change thumb mode
    * SHIFT + ALT + Arrow left/right - Jump to previous/next thumb
    * ENTER - Change thumb to use shown frame