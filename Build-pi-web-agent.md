To build pi-web-agent:
You'll need:
* yuicompressor.jar - place it in your home directory.

1. Clone the project or download the zip.

2. If you cloned the project change branch otherwise extract the zip.

3. Edit the _main_part1.htm in the templates directory, remove all lines except

>  \<link rel="stylesheet" href="//code.jquery.com/ui/1.11.0/themes/smoothness/jquery-ui.min.css"\>

>  \<script src="//code.jquery.com/ui/1.11.0/jquery-ui.min.js"\>\</script\> 

from the \<html\> tag until the \<!--[if lt IE 8]\> (excluded)

4. Run build.sh

5. Run install.sh

6. You may now checkout all changes and go back to the master branch (if you work with git) otherwise you don't need the zip contents after install.