Obtain icons from [here.](https://insights.bookbub.com/bookbub-follow-bookmark-buttons-for-authors-websites/)

Use [this](https://image.online-convert.com/convert-to-svg)
 to convert icons from PNG to SVG. 

Change filename to socialmedianame.svg

Alternatively, create svgs yourself, using [these instructions.](https://github.com/sbellbooks/firstsite/wiki/How-to-make-a-new-SVG-social-media-icon-from-scratch)

Drop SVG files into /layouts/partials/svg

Open SVG files in TextMate. 

Delete the xml version and doctype declaration (1st three lines). 

Replace what immediately follows "svg" with this {{ with .size }} height="{{ . }}" {{ end }} style="enable-background:new 0 0 67 67; fill: {{ .color }};" version="1.1" viewBox="0 0 67 67" width="{{ .size }}" xml:space="preserve" -- quit before you reach xmlns="http://www.w3.org/2000/svg

In some cases, you will have to make further tweaks to the header (order of viewport, etc.) and/or color/fill in order to achieve the effect you want. You will need to do the next few steps first in order to see what you're working with.

Alter social-follow.html in TextMate by copying the last icon and changing relevant text to reflect the new icon. Make sure you also change the icon name in the style tag. 

Alter config.toml to include the new parameter and URL

Alter css/additional-social-icons.css to add style info for the new icons and their teeny-tiny open-new-window SVGs. 