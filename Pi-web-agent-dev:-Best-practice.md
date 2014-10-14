## Some developer guidelines in order to keep up with latest pi-web-agent changes.

**Development of a new module:**

1. Place your html code in _/usr/libexec/pi-web-agent/templates_ . Name it extensionname_controller.htm .
2. Place any non-executable python modules in _/usr/libexec/pi-web-agent/objects_
3. Place your extension module (executable) in _/usr/libexec/pi-web-agent/cgi-bin/toolkit_
4. Place the api of your extension module in the same directory and name it as your extension module plus _api. For instance if **extension_manager.py** is your extension, the api module will be **extension_manager_api.py** .
5. From your extension main module (described on 4) import the **view**, **output** and **get_template** from framework. (See **firewall_manager**, **camera_manager** and **startup_manager** modules for examples)
6. Call **get_template('extensionname_controller')** to get the path of your html template.
7. Send the template to the client by opening the template file, sending its contents to view: view.setContent('Your title', file.read()) and finally calling output(view, cgi.FieldStorage())
8. Every other functionality should be accessed through the api. The API must return a json response (with **composeJS** from **HTMLPageGenerator** module). From that response, on client side (and only on client side) render your html template with javascript.