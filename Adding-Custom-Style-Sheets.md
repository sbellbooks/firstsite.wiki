from Hugo Ananke Theme documentation: 

Custom CSS
You can override the built-in css by using your own. Just put your own css files in the static directory of your website (the one in the theme directory also works but is not recommended) and modify the custom_css parameter in your config file. The path referenced in the parameter should be relative to the static folder. These css files will be added through the header partial after the built-in css file.

For example, if your css files are static/css/custom.css and static/css/custom2.css then add the following to the config file:

    [params]
      custom_css = ["css/custom.css","css/custom2.css"]

Specific instances: 

Any time documentation tells you to include a link in your <head> file (as with adding new adobe fonts to your project, for example), you have to instead 1) create a .css file that @import(s) that link (see /static/css/caslon-pro-font.css); and 2) include that .css file in the config.toml list of custom .css files to access. (In the case of a font, you have to also define a .class that applies that font family -- for example, this is done in firstsite for .caslon in the caslon-pro-font.css.) 

This process is also detailed here: Adding custom style sheets to [deal with MailChimp embedded forms.](https://github.com/sbellbooks/firstsite/wiki/Dealing-with-Mailchimp-embedded-forms) 
