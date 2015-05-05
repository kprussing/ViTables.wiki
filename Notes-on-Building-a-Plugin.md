Introduction
============

This is beginning as a string of notes that I noticed wile building a plugin.  I began work on building a plug in to view a dataset as an image instead of a table.

Setup
-----

I started working off the development branch because that is where the current work is happening.  This means the version is 2.2a1.  The development branch uses `setuptools` instead of `distutils` which means the `develop` target is an option.  The catch is, the executable no longer dynamically recognizes plugins.  The work around is to pass the entry points to the script using a setup script in the plugin directory.

    ...
    setup(
        ...
        
        install_requires = ["ViTables >2.1",],
        dependency_links = [
            "https://github.com/uvemas/ViTables@f6cb68227e10bf0658fd11b8daa56b76452b0341#egg=project-version"
        ],

        entry_points = {
            "vitables.plugins" : 
            "myplugin = myplugin:TargetClass"
        }
        ...
    )

Note that this also indicates that the development branch of ViTables needs to be installed.  You might have to hand install that.

The Class
---------

The class defined in the plugin _must_ have the attribute `UID`.  I suspect this is associated with needing to inherit from a Qt base class.

Actually, it turns out that `vitables.plugins` assumes that the class has the fields `UID` which appears to be a unique id (`'vitables.plugins.import_csv'`), `NAME` which is often the `plugin_name`, and a `COMMENT`.  I'm not quite sure why these don't go to the default.  The Qt idea was a red herring.


The About Page
--------------

The quickest hack to get the information page on the preferences dialog is to just import `vitables.plugins.aboutpage.AboutPage` and mimc the about information from the `helpAbout` method in the `ImportCSV` class.  In the docstring, there is a little more information about what is going on.

Logging
-------

For some reason, using the logging module is not reliable.  It works in the constructor; however, later calls (like attaching an action) do not trigger a call to the proper module.  This is something to keep in mind.  Print statements might be a better route.

I'm starting to understand.  In the `vitables.start` module, there is a method `_setup_logger` that gets the root logger and sets the verbosity level for the logger.  It then adds a temporary stream handler to the logger; however, the logging level is never set for the handler.  At the end of the `gui` method, the stream handler is removed from the root logger before passing control to the app.

One way to send messages to the logger is to simply call

    vitables.utils.getGui().logger.write('the message')

but that does not preserve the logging message format.

And I found it!  In `vitables.vtgui.VTGui.setup_logger_window`, the `vitables` logger is grabbed and the logging window is set as the stream handler.  The root logger is not handled.  A work around is to add the GUI's logging window as a stream to handle my logging calls.  Getting the logging to the file should Just Work™ because the file handler is added to the root logger.  Getting the logging to the console might be trickier; however, I don't really care enough right now to figure it out.  Add to that the fact that most users will simply double click which means no console any way.

Miscellaneous
-------------

+   To add a window to the workspace, you need to access `vitables.utils.getGui().workspace`.  Then, create the widget (`widget = QtGui.QLabel("test")`) and use the `addSubWindow` to get the [`QMdiSubWindow`](http://doc.qt.io/qt-4.8/qmdisubwindow.html).  This is because the workspace is a [`QMdiArea`](http://doc.qt.io/qt-4.8/qmdiarea.html#details).

+   Once you have added a window to the workspace, you must add some details to prevent a silly attribution error.  When the app closes, it checks all of the children windows in the workspace for field `dbt_leaf` which has an attribute `filename`.  If the file name is open, the application sends the signal to close to the sub window.  A work around is to define a named tuple that will hold the correct field.  And that is not quite working.  

+   The `dbt_leaf` needs to be placed on the WMidSubWindow, but I can't seem to get it to persist.  When I try to define the image viewer widget and use `pyqtgraph.ImageView` as a sub widget, it overfills the sub window.