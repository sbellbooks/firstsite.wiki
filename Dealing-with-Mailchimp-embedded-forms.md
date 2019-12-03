If the embedded form exhorts you to include a link tag in your head file, you instead need to import the style sheet into a custom .css file. To correctly place/structure/name etc. the custom .css file, follow [the instructions here.](https://github.com/sbellbooks/firstsite/wiki/Adding-Custom-Style-Sheets) 

The import should be the first line (or one of the first lines) in the .css file. Use the @import command and [this syntax)](https://developer.mozilla.org/en-US/docs/Web/CSS/@import) -- don't forget the trailing semi-colon!). 

Any styles included in the embedded form (i.e., other styles that you've removed from the mailchimp embedded form) follow the imports, and your modifications follow the mailchimp styles and override them. 