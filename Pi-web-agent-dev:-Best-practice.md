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

***

**Developing C based modules**

You may want to write your module in C to get optimal performance. This is possible if your module satisfies the following:

1. All the html code is stored in the templates/ directory.

2. Your javascript code is either in-line the HTML or loaded from a file in css/ directory (recommended)

3. Dynamically generated HTML only happens on client side.

From then, the only thing that your C file does is read from a file (the template) and print it out using the [framework.c](https://github.com/vaslabs/pi-web-agent/blob/master/usr/libexec/pi-web-agent/etc/config/framework.c) methods. You have to place the framework.c under /usr/libexec/pi-web-agent/etc/config/ in order to compile your module (see [index.c](https://github.com/vaslabs/pi-web-agent/blob/master/usr/libexec/pi-web-agent/cgi-bin/index.c) for example).

Your API may be written in C if you know how to access your data needed or with Python, but to maintain optimal performance try to find a way to do it with C (see [live_info.c](https://github.com/vaslabs/pi-web-agent/blob/master/usr/libexec/pi-web-agent/cgi-bin/toolkit/live_info.c) for an API example) 