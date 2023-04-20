**WARNING: These notes are obsolete!**  BEAST 2.7 includes major modifications to BEAUti which mean that much of what is written here is no longer accurate (if it ever was).

This file contains some notes that I've collected during the process of writing BEAUti templates.  Keep in mind that I am not at all an expert at this and many (all?) of these notes may be flawed or just plain wrong.  That said, believing these things to be correct has allowed me to generate at least one non-trivial BEAUti template.

Due to the complexity of BEAUti, I take an empirical approach to template design:

1. Strip the existing Standard.xml template down to the absolute bare essentials needed for BEAUti to load successfully, import an alignment successfully and save the resulting model to disk.  (The stripped-down template that I use is [here](https://gist.github.com/tgvaughan/21bed31f550544b2e565).)

2. _Slowly_ flesh this template out, with reference to Standard.xml, testing _every_ line to make sure that BEAUti still runs.

This is the only approach that has led me to any success for non-trivial templates.  If I try to introduce too many (i.e. 2) changes I find that I'm more-or-less guaranteed to have BEAUti produce some opaque error that can take hours to sort out (if ever).

General notes
-------------

* The template is a regular BEAST XML file containing a `<beauticonfig>` element.

* When BEAUti loads, the objects corresponding to all elements besides the `<beauticonfig>` element are created - i.e. a prototype BEAST model is created in memory.  In the Standard.xml template, these elements are at the end of the file.

* It is **not** currently the case that any BEAST 2 Runnable can be used in place of MCMC in this default model.  BEAUti assumes that the Runnable is of this type, and raises errors if it is not.  For instance, BEAUti attempts to cast the Runnable to type MCMC during initialization.  Additionally, BEAUti will attempt to add a "data" input to whatever Runnable you provide.

* The `BeautiSubtemplate` class and, by extention, the `BeautiAlignmentProvider` assume that it is a `GenericTreeLikelihood` that the alignment is being handed to.  If you have some other arbitrary `Distribution` that you'd like the existing BEAUti classes to hand an alignment to, forget about it.  You'll have to write your own BeautiSubTemplate class or somehow coerce your `Distribution` into a `GenericTreeLikelihood`.

Input Editors
-------------

* InputEditors are chosen on the basis of the class of the Input rather than
  the class of the BEASTObject they hold.

* Each InputEditor object lives only for the duration it is displayed on the screen.

* List inputs can only be edited by ListInputEditors.

* The default ListInputEditor does _not_ make use of custom InputEditors to edit elements of the list input.

* ListInputEditors are dangerous, as they muck with the model without being asked.

* It is possible for InputEditors to dynamically create new BEASTObjects to serve as values for the input the editor is managing.  However, after setting the new value of `m_input`, be sure to call `BEASTObjectPanel.addPluginToMap(bo, doc)` where `bo` is the newly created BEASTObject and `doc` is the `BeautiDoc` instance held in the `InputEditor` field of that name.

* InputEditor classes must be located in a package named beast.app.**, otherwise they will not be used.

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

Subtemplates
------------

Warning: I'm still very confused about subtemplates and the way they are used by BEAUti.
* In the case of tree prior subtemplates, the `id` attribute is deCamelCased to produce a "De Camel Cased" title for the subtemplate.
* It seems to be important that the value of the `id` attribute be the same as the prefix (the bit before the partition id) of the value of the `mainid` attribute.

SNAFU: Expected errors
----------------------

* The following appears when an alignment is loaded using the `Standard.xml` template:
```
class beast.evolution.sitemodel.SiteModel != interface beast.evolution.sitemodel.SiteModelInterface
class beast.evolution.substitutionmodel.JukesCantor != class beast.evolution.substitutionmodel.SubstitutionModel$Base
java.lang.IndexOutOfBoundsException: Index: 0, Size: 0
        at java.util.ArrayList.rangeCheck(ArrayList.java:653)
        at java.util.ArrayList.get(ArrayList.java:429)
        at beast.evolution.operators.DeltaExchangeOperator.initAndValidate(DeltaExchangeOperator.java:120)
...
```
This is complately normal behaviour, so if you see this while trying to debug a BEAUti template problem look elsewhere.

Don't understand yet:
---------------------

* `if="isinitializing"`
