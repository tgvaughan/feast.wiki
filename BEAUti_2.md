Overview
--------

* The template is a regular BEAST XML file containing a `<beauticonfig>` element.
* When BEAUti loads, the objects corresponding to all elements besides the `<beauticonfig>` element are created - i.e. a prototype BEAST model is created in memory.  In the Standard.xml template, these elements are at the end of the file.

Input Editors
-------------

* InputEditors are chosen on the basis of the class of the Input rather than
  the class of the BEASTObject they hold.

Partitions
----------

