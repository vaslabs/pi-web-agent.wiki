## Some developer guidelines in order to keep up with latest pi-web-agent changes.

**Development of a new module:**

1. Place your html code in /usr/libexec/pi-web-agent/templates . Name it extensionname_controller.htm .
2. Place any non-executable python modules in /usr/libexec/pi-web-agent/objects
3. Place your extension module (executable) in /usr/libexec/pi-web-agent/cgi-bin/toolkit
4. Place the api of your extension module in the same directory and name it as your extension module plus _api. For instance if extension_manager.py is your extension, the api will be extension_manager_api.py .
5. From your extension main module (described on 4) import the view, output and get_template from framework. (See other modules for examples)
6. Call get_template('extensionname_controller') to get the path of your html template.
7. Every other functionality should be accessed through the api. The API must return a json response. From that response, on client side (and only on client side) render your html template with javascript.