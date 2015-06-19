Overview
--------

* The template is a regular BEAST XML file containing a `<beauticonfig>` element.
* When BEAUti loads, the objects corresponding to all elements besides the `<beauticonfig>` element are created - i.e. a prototype BEAST model is created in memory.  In the Standard.xml template, these elements are at the end of the file.

* It is **not** currently the case that any BEAST 2 Runnable can be used in place of MCMC in this default model.  BEAUti assumes that the Runnable is of this type, and raises errors if it is not.  For instance, BEAUti attempts to cast the Runnable to type MCMC during initialization.  Additionally, BEAUti will attempt to add a "data" input to whatever Runnable you provide.

Input Editors
-------------

* InputEditors are chosen on the basis of the class of the Input rather than
  the class of the BEASTObject they hold.

* Each InputEditor object lives only for the duration it is displayed on the screen.

* List inputs can only be edited by ListInputEditors.

* The default ListInputEditor does _not_ make use of custom InputEditors to edit elements of the list input.

* ListInputEditors are dangerous, as they muck with the model without being asked.

Partitions
----------

* A partition is a portion of sequence data that may have its own site model, clock model and tree.
* These items may also be shared between one or more partitions.
* Whenever it occurs in the template XML, string "$(n)" is substituted for each partition name in turn.
* The BEASTObject id suffixes ".s:$(n)", ".c:$(n)" and ".t:$(n)" have special hard-coded significance.

Connectors
----------

* Connect components of a subtemplate to the model described by the main template.
* Connection happens at startup, and every time a panel is refreshed.

SNAFU: Expected errors
----------------------

* The following appears when an alignment is loaded using the `Standard.xml` template.  This is nothing to worry about:
```
class beast.evolution.sitemodel.SiteModel != interface beast.evolution.sitemodel.SiteModelInterface
class beast.evolution.substitutionmodel.JukesCantor != class beast.evolution.substitutionmodel.SubstitutionModel$Base
java.lang.IndexOutOfBoundsException: Index: 0, Size: 0
        at java.util.ArrayList.rangeCheck(ArrayList.java:653)
        at java.util.ArrayList.get(ArrayList.java:429)
        at beast.evolution.operators.DeltaExchangeOperator.initAndValidate(DeltaExchangeOperator.java:120)
        at beast.core.BEASTInterface.initByName(BEASTInterface.java:83)
        at beast.app.beauti.SiteModelInputEditor.init(SiteModelInputEditor.java:81)
        at beast.app.draw.InputEditorFactory.createInputEditor(InputEditorFactory.java:255)
        at beast.app.draw.InputEditorFactory.createInputEditor(InputEditorFactory.java:136)
        at beast.app.beauti.BeautiPanel.refreshInputPanel(BeautiPanel.java:225)
        at beast.app.beauti.BeautiPanel.refreshInputPanel(BeautiPanel.java:276)
        at beast.app.beauti.BeautiPanel.refreshPanel(BeautiPanel.java:211)
        at beast.app.beauti.Beauti.refreshPanel(Beauti.java:658)
        at beast.app.beauti.Beauti$9.stateChanged(Beauti.java:1156)
...
```

Don't understand yet:
---------------------

* `if="isinitializing"`
