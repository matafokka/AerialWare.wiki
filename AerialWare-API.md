# Introduction
This API can be used to integrate AerialWare into your own software.

# Images

## `loadImageFromFile(path: str)`
Loads image from given path and jumps to Step 2


## `loadImageFromQImage(image: QImage)`
Loads image from given `QImage` and jumps to Step 2


## `loadImageFromQPixmap(pixmap: QPixmap)`
Loads image from given `QPixmap` and jumps to Step 2


# Meridians

## `getPathByMeridiansPointsPx()`
Returns list with points in pixels representing flight path by meridians.

**Please note:** all points are sorted as a plane should fly.


## `getPathByMeridiansPointsDeg()`
Returns list with points in geographic coordinate system representing flight path by meridians.

**Please note:** all points are sorted as a plane should fly.


## `getPathByMeridiansLinesPx()`
Returns list with lines in pixels coordinates without turns representing flight path by meridians.

**Please note:** all points of lines are sorted as a plane should fly.


## `getPathByMeridiansLinesWithTurnsPx()`
Returns list with lines in pixels with turns representing flight path by meridians.

**Please note:** points of lines are NOT sorted as a plane should fly. You can use even lines, as they're representing turns, to sort things out. Or just get path without turns.


## `getPathByMeridiansLinesDeg()`
Returns list with lines in degrees without turns representing flight path by meridians.

**Please note:** all points of lines are sorted as a plane should fly.


## `getPathByMeridiansLinesWithTurnsDeg()`
Returns list with lines in degrees with turns representing flight path by meridians.

**Please note:** points of lines are NOT sorted as a plane should fly. You can use even lines, as they're representing turns, to sort things out. Or just get path without turns.

# Horizontals

## `getPathByHorizontalsPointsPx()`
Returns list with points in pixels representing flight path by horizontals.


## `getPathByHorizontalsPointsDeg()`
Returns list with points in geographic coordinate system representing flight path by horizontals.


## `getPathByHorizontalsLinesPx()`
Returns list with lines in pixels coordinates without turns representing flight path by horizontals.


## `getPathByHorizontalsLinesWithTurnsPx()`
Returns list with lines in pixels with turns representing flight path by horizontals.


## `getPathByHorizontalsLinesDeg()`
Returns list with lines in degrees without turns representing flight path by horizontals.


## `getPathByHorizontalsLinesWithTurnsDeg()`
Returns list with lines in degrees with turns representing flight path by horizontals.


# Lengths

## `getPathLengthByMeridians()`
Returns length of path by meridians without turns in meters.


## `getPathLengthByMeridiansWithTurns()`
Returns length of path by meridians with turns in meters. This value is approximate.


## `getPathLengthByHorizontals()`
Returns length of path by horizontal without turns in meters.


## `getPathLengthByHorizontalsWithTurns()`
Returns length of path by horizontal with turns in meters. This value is approximate.


# Aerial parameters

## `getMaxArea()`
Returns maximum area in meters to be captured in dict: `{"w": width, "h": height}`


## `getCameraRatio()`
Returns m/px ratio entered by user.


## `getCameraResolution()`
Returns camera resolution in dict: `{"w": width, "h": height}`


## `getFlightHeight()`
Returns flight height in meters.


## `getFocalLength()`
Returns focal length in mm.
