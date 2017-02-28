### PyQt promoted widgets and py2exe

If you create a widget subclass that you promote to in an .ui file, make sure the subclass is imported somewhere. Py2exe appears to get rid of classes / modules that are not used anywhere, and that causes the Windows executable to fail to find them. You **might** need to mark the promoted class' include file as global in QtDesigner, too.

As an example, see the ChatLineEdit class (as of 0.12.2).