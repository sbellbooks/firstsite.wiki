Obtained icons from [here.](https://insights.bookbub.com/bookbub-follow-bookmark-buttons-for-authors-websites/)

Used [this](https://onlineconvertfree.com/convert-format/png-to-svg/)
 to convert icons from PNG to SVG. 

Change filename to socialmedianame.svg

Dropped SVG files into /layouts/partials/svg

Opened SVG files in TextMate and replaced header with header from other SVGs that work with the site. To whit: <svg{{ with .size }} height="{{ . }}" {{ end }} style="enable-background:new 0 0 67 67; fill: {{ .color }};" version="1.1" viewBox="0 0 67 67" width="{{ .size }}" xml:space="preserve"

NOTE: in process of revising this process :-) and so I don't forget, this time I eliminated only the first line and then replaced the svg v 1 declaration with my header, and it worked. 

Removed all other sizing and styling data. 

Altered social-follow.html in TextMate by copying the last icon and changing it to reflect the new icon. 

Altered config.toml to include the new parameter and URL