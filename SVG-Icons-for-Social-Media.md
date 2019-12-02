Obtained icons from [here.](https://insights.bookbub.com/bookbub-follow-bookmark-buttons-for-authors-websites/)

Used [this](https://image.online-convert.com/convert-to-svg)
 to convert icons from PNG to SVG. 

Change filename to socialmedianame.svg

Dropped SVG files into /layouts/partials/svg

Opened SVG files in TextMate. 

Deleted this: <?xml version="1.0" standalone="no"?>
<!--<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 20010904//EN"
 "http://www.w3.org/TR/2001/REC-SVG-20010904/DTD/svg10.dtd">. -->

Replaced what immediately follows "svg" with this {{ with .size }} height="{{ . }}" {{ end }} style="enable-background:new 0 0 67 67; fill: {{ .color }};" version="1.1" viewBox="0 0 67 67" width="{{ .size }}" xml:space="preserve" -- quit before you reach xmlns="http://www.w3.org/2000/svg

Altered social-follow.html in TextMate by copying the last icon and changing it to reflect the new icon. 

Altered config.toml to include the new parameter and URL