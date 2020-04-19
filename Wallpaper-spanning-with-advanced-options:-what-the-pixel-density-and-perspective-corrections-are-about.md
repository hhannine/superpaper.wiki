| | | |
|:-------------------------:|:-------------------------:|:-------------------------:|
|<img width="1804" alt="simple span" src="https://raw.githubusercontent.com/wiki/hhannine/superpaper/images/sunset-behind-moun-irl-simple.jpg">  Simple span |  <img width="1804" alt="ppi+bezels span" src="https://raw.githubusercontent.com/wiki/hhannine/superpaper/images/sunset-behind-moun-irl-ppi.jpg"> PPI+bezels |<img width="1804" alt="ppi+bezels+perspective span" src="https://raw.githubusercontent.com/wiki/hhannine/superpaper/images/sunset-behind-moun-irl-persp.jpg"> PPI+bezels+perspectives|
|<img width="1604" alt="simple output" src="https://raw.githubusercontent.com/wiki/hhannine/superpaper/images/sunset-behind-moun-simple.png">  Wallpaper image |  <img width="1604" alt="ppi+bezel output" src="https://raw.githubusercontent.com/wiki/hhannine/superpaper/images/sunset-behind-moun-ppi.png"> Wallpaper image |<img width="1604" alt="ppi+bezel+perspective output" src="https://raw.githubusercontent.com/wiki/hhannine/superpaper/images/sunset-behind-moun-persp.png"> Wallpaper image|

This is going to be a description of what the advanced spanning options do and how to configure them.

## What are these advanced spanning options

Above you can see how the spanned wallpaper looks like on the display setup with different advanced options enabled. Left display is a 27" 4K monitor and the right one is a 25" 1440p display in portrait.

In the left column is shown for reference what the simple span looks like: it is just the original image cut up by display resolution and then shown on each display. This means that display pixel size is going to affect the shown image: larger pixels means the image is scaled up in size. Think of a 1080p laptop screen versus a 1080p TV: the image is split evenly between them and then scaled up immensely on the TV. Bezels are not taken into account and the image continues on the second display where it ended on the first one. This is what most multi monitor wallpaper tools do. If your displays are of the same size and resolution, aside from bezels, this issue does not affect you.

In the middle column is shown what the wallpaper looks like when the pixel sizes are taken into account. The image is essentially divided between the screens to have "the same amount of image per unit length" and to do this the physical sizes and positions of the displays are needed. Superpaper attempts to detect the display sizes automatically and guesses what arrangement your monitors are in based on the topology of your desktop but you will need to adjust the display positions shown in the preview as necessary. In the upper image it can be seen that the image is not scaled up anymore on the right display and the wallpaper is aligned on the whole length of the display border. However, it looks like as if the image is bent; horizontal lines in the image are bent sharply at the display bezels. This happens because the displays are rotated to face the viewer/camera.

In the right column the bent lines are fixed by adjusting the perspective of the image on the display on the right. This is done by telling Superpaper where the viewer's head / camera is located respective to the displays and how the displays are tilted and swiveled relative to each other. In the above example image both of the displays are told to have been tilted 5 degrees up and the right display is swiveled 35 degrees counterclockwise around the left edge of that display. This creates an illusion that the wallpaper continues in the plane of the left display; as if the image is not rotated at all while the display of course is. In other words the image is made to look like it was on a single large display that is in the same plane as the left display and that continues behind the right display.


## How to configure these features

### Bezel correction

### Pixel density (PPI) correction

### Perspective correction