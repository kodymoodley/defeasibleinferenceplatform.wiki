The DIP Plugin is a [https://protegewiki.stanford.edu/wiki/DLQueryTab DLQueryTab]-style plugin for the [http://protege.stanford.edu Protégé Desktop Ontology Editor] (version 5.0 and higher) allowing users to specify which SubClass axioms in their ontologies should hold "in general" but permit exceptions. For example, the axiom: Student SubClassOf not (pays some Tax) does not permit exceptions like: EmployedStudent SubClassOf Student and (pays some Tax). EmployedStudent would be unsatisfiable in an ontology containing these two statements. However, in DIP one is able to "flag" the former axiom to be treated by the reasoner as a "generalised statement that permits exceptions". DIP is then able to provide reasoning services that derive sensible conclusions with these statements. 

In particular, DIP allows the user to:

* Toggle SubClass axioms in the ontology to be treated as generalisations (called defeasible SubClass axioms).

* Identify the class expressions violating defeasible SubClass axioms (these class expressions are known as exceptions).

* Find all _named_ SuperClasses of a user-specified class expression from ontologies containing defeasible SubClass axioms.

* View all defeasible and regular SubClass axioms in the ontology in separate views.

The plugin can be enabled in Protégé via the <tt>Window->Tabs</tt> menu item. The component views of the plugin are also accessible via the <tt>Window->Views->DIP views</tt> menu item.

<!--The most recent plugin release can be downloaded in Protégé via the <tt>File->Check for plugins...</tt> menu item.-->
