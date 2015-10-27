# Critical Files and Folders
## `app/`
This is the root of the application and contains all of the source code we care about.

### `app/modules`
This folder contains the configuration scripts for modules. 
`module.js` contains the `tsModule` class, which serves as the parent class for module classes. For an example of a module class, see `tsModuleTest` in `test.js`.

`module-list.js` contains an array of instantiated module classes.

`modules.html` is where new scripts in the modules folder are imported to the app. 

### `app/scripts`
This folder came as part of the original Polymer Starter Kit and contains a script for scaling the app to different devices. This folder is probably best left alone.

### `app/elements`
This contains the files and folders for the application's Web Components. Strictly speaking, one does not need to change anything in this folder in order to add a module to the application. Writing a module in `app/modules` (by following the test module's example) will result in a new module being placed in the application.

A new Web Component need only be created if the module requires its own page (which most will). To create a new page, follow the example of `app/elements/test-page` which is an example Web Component for the `tsModuleTest` module. Once a new Web Component is created, it must be imported into `elements.html`.

`routing-app.html` does not need to be modified, as the module is added to the router imperatively by JavaScript located in `app/index.html`.
