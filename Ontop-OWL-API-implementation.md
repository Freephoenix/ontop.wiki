For more information about Ontop: [Ontop official wiki ](https://github.com/ontop/ontop/wiki).

# Quest OWL API implementation

Quest was extended with OWL Reasoner features. OWL API provides an interface for OWL reasoners ([OWLReasoner](http://owlcs.github.io/owlapi/apidocs_4_2_3/org/semanticweb/owlapi/reasoner/OWLReasoner.html)) that specifies the expected behavior for an OWL reasoner. Quest implements this interface by extending the OWL API abstract class OWLReasonerBase and by adding custom behavior for some of missing implementation. Supported OWL reasoner features are described below.

This implementation aims at take the most advantage of the Ontop efficient implementation of TBox Reasoning for DL-Lite based on Directed Acyclic Graphs (DAG).

## Supported entailments check

### Class Expressions
Implemented:

    NodeSet<OWLClass> getSubClasses(OWLClassExpression ce, boolean direct)
    NodeSet<OWLClass> getSuperClasses(OWLClassExpression ce, boolean direct)
    Node<OWLClass> getEquivalentClasses(OWLClassExpression ce)

OWLClassExpressions `ObjectComplementOf` and `ObjectIntersectionOf` are not supported at the moment.


### Object Type Expressions
Implemented:

    NodeSet<OWLObjectPropertyExpression> getSubObjectProperties(OWLObjectPropertyExpression pe, boolean direct)
    NodeSet<OWLObjectPropertyExpression> getSuperObjectProperties(OWLObjectPropertyExpression pe, boolean direct)                         
    Node<OWLObjectPropertyExpression> getEquivalentObjectProperties(OWLObjectPropertyExpression pe)
    Node<OWLObjectPropertyExpression> getInverseObjectProperties(OWLObjectPropertyExpression pe)


### Axioms 




## Developer Guide

### Translation from Ontop classes to OWL API classes

The class `it.unibz.inf.ontop.owlapi.OWLAPITranslator2QLOWL` implements methods to translate from Ontop classes related to expressions to OWL API classes. For each of the translations two methods should be created.
Example:

    OWLObjectPropertyExpression translate(ObjectPropertyExpression op);
    NodeSet<OWLObjectPropertyExpression> translateObjPropertyToNodeSet(Set<ObjectPropertyExpression> itOPclasses);



This class is not complete. Methods should be added when needed.


### Mapping between AxiomType and method to check entailment