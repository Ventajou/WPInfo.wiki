## Overview

WPInfo will, by default, select the appropriate sized-image from its library of image files, based on the current screen resolution. In some scenarios however you might want to force the resolution of the background image to a particular size:

* If you're running it as the System user, the current resolution is often assumed by the .NET Framework to be 1024x768 (which is quite likely the wrong aspect ratio for your screen, nowadays)
* If you're running it on a machine with 2 screens of different resolutions, you may want to force the resolution to be the higher of the two (or the one with a specific aspect ratio)
* You might want to generate multiple images of different sizes on the same computer (for example, for different screens or aspect ratios)
* You could specify the combined size of a multi-monitor desktop and have the background image "fit", "fill" or "tile" that non-standard size

## How It's Done

When you run WPInfo (and this applies whether you're using command-line silent mode or GUI mode) you need to provide the /Resolution parameter, like so:

    WPInfo /LoadFile=MyDesktop.wpi /Resolution=1920x1080 /Silent
