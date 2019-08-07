In this chapter you will find some details on the internals of the rete
implementation. Please read the [overview over rete](./Rete algorithm in C++)
to get a general overview on how the algorithm works.

[[_TOC_]]

## Code

The code is structured to resemble the rete network structure. You will find 
the classes

- rete::Network
- rete::WME
- rete::Token
- rete::AlphaNode
- rete::AlphaMemory
- rete::BetaNode
- rete::BetaMemory
- rete::AlphaBetaAdapter
- rete::ProductionNode, rete::AgendaNode
- rete::Agenda

which are directly related to the structure of the rete network as described
before. There are also a few yet unmentioned classes, especially:

- rete::Builtin
- rete::Accessor

The following sections will give some additional information on some of these
classes.

### rete::Network

While the rete network is constructed implicitely by connecting nodes, the
Network-class contains a single node which should be used as the top-level
entry point into the network. It also provides a method to create a description
of the current state of the network in a dot-file format. Whenever you see an
image of a rete nework in this wiki, it was created through the dot-export of
the network class.

### rete::WME

This is the base class for all WMEs you want to process through the network and
defines an interface to be implemented by them.

### rete::TupleWME

The TupleWME is a template class which can be used to easily implement simple
WMEs that hold multiple values. It was implemented as a utility class to support
custom builtins that need to store one or more computed values.

### rete::AlphaNode

This is the base class for all AlphaNodes. If you want to use your own data
types and implement checks on them, this is the interface to use.


### rete::Builtin

The builtin classes are additional operations that are executed on some
variables. Note: Not on WMEs, not on tokens, but variables. A variable points
to some part of a WME inside a token, e.g. the object-part of a triple.
With builtins you can implement computations or checks that are different than
the aforementioned ones. You could e.g. check if the numeric values in two
different WMEs are equal, or which one is bigger, or you could 
add/subtract/multiply/... them and access the result further down in the
network.

Currently only a few builtins are actually implemented, namely some math
operations and comparisons.

### rete::Accessor and derived classes

When a builtin (or any other node) wants to check some property of a WME, it
does not really need to know the type of WME, only the type of the property to
check. To grant access to the internals of WMEs without exactly knowing its type
I use the concept of _acccessors_. The accessors in rete-core are simply
interfaces to be implemented for the different WME types.

The idea is the following: On construction of the network you know exactly which
types of WMEs the tokens that arrive at the different nodes contain. Thus you
can provide an accessor specifically for this type of WME, which grants access
to a value of a type that the node needs for its check. E.g., a TripleAccessor
can currently interpret subject, predicate or object of a Triple as a string or
a numeric value. A node might want to check if a value is greater than a given
constant, so you hand it the TripleAccessor you configured accordingly -- the
node has no idea of triples, just of numeric values.

In general you probably don't want to mess with these things directly, but
rather use the _rule parser_ to generate them for you. That is actually the
reason they were implemented in the first case: To make the parser and reasoner
extensible.


#### rete::StringAccessor, NumberAccessor, TupleWMEAccessor, ...

Currently, there are two interfaces of accessors:

The **rete::StringAccessor** interfaces generally provides access to strings,
while **rete::NumberAccessor** lets to access numbers. Note that the latter also
implements the string accessor interface, so that numbers can also be
interpreted as strings.

You can use `accessor->canAs<rete::NumberAccessor>()` to check the type, and
```c++
auto numAcc = accessor->as<rete::NumberAccessor>();
if (numAcc->canGetFloat())
{
    float value = numAcc->getFloat();
}
```
To extract a value. The `canGetFloat()` check is optional: It determines if the
underlying datatype can be (more or less) safely cast to a float. 
`canGetFloat()` returns `false` if the underlying datatype is a `double`, just
as `canGetInt()` does if it would try to convert from `long`, `float` or
`double`, etc., you get the idea.

One implementation of this interface is the `rete::TupleWMEAccessor`, which
simply returns the n-th value from a `rete::TupleWME`. Please be aware that the
accessor itself **does not check** of the given WME is of correct type.


### rete::GenericJoin

When I started this project, everything was focused an triples only to get a
first version running, and there were special TripleJoin-nodes etc. But by now,
since the introduction of aforementioned accessors, one generic join class
suffices for all join operations. It accepts pairs of accessor objects, which
are then applied to the respective token and WME to extract and compare values.
This is also the reason why the accessors need to implement the methods
```c++
bool canCompareValues(const Accessor& other); # and
bool valuesEqual(Accessor& other, Token::Ptr token, WME::Ptr wme);
```


