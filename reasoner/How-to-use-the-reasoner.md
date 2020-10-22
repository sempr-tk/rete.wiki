After reading about the [general concepts](<./Rule based forward reasoner>)
of the reasoner it is time to look at _how_ it can be used. In general you will
face a scenario in which you get some observations and want to infer more
information through domain specific knowledge you can provide. The latter is the
source for the _rules_ the reasoner should use.

[[_TOC_]]

## The usual procedure

So, let's consider a simple blocks world scenario, where we have instances of blocks,
information about their color and their position relative to each other. We
might want to infer things like _"which block is placed on a red block?"_, or
_"which block is left of a block that is not known to be red?"_. Or maybe the
blocks have an edge width and you want to infer their volume? We can do this.

> Note: The full example can be found as `Blocksworld.cpp` in the projects
examples-folder. The following lines are a slightly modified excerpt of it,
boiled down to the main takeaways.

The usual procedure is the following:

1. Create a `rete::RuleParser` and a `rete::Reasoner`.
    - Optional: Register additional `NodeBuilder` classes to extent the
      capabilities of the parser (see 
      [How to extend it](<./How to extend the reasoner>))
    - Optional: Register a callback for assertions and retractions.
1. Load the rules -- from a file, the network, ... whatever. (In the examples
   the rules are hardcoded.)
1. Use the RuleParser to extent the rete network of the reasoner.
1. Add facts and evidences.
1. Call `rete::Reasoner::performInference()` to execute all activated rules,
probably adding more data and thus activating more rules, until the agenda is
empty.

The following snippet implements the above example:

```c++
#include <fstream>

#include <rete-rdf/ReteRDF.hpp> // for Triple-WMEs
#include <rete-reasoner/AssertedEvidence.hpp>

#include <rete-reasoner/Reasoner.hpp>
#include <rete-reasoner/RuleParser.hpp>

using namespace rete;

void save(Network& net, const std::string& filename)
{
    std::ofstream out(filename);
    out << net.toDot();
    out.close();
}

int main()
{
    RuleParser p;
    Reasoner reasoner;

    p.parseRules(
        "[OnARedBlock: (?b1 <on> ?b2), (?b2 <color> <red>) -> (?b1 <on-red-block> ?b2)]\n"
        "[LeftOfANotRedBlock:"
            "(?b1 <left-of> ?b2), noValue { (?b2 <color> <red>) }"
            "-> (?b1 <left-of-not-red-block> ?b2)]\n"
        "[BlockVolume:"
            "(?b <type> <block>), (?b <edge-size> ?len), mul(?volume ?len ?len ?len)"
            "-> (?b <volume> ?volume)]",
        reasoner.net()
    );
    
    // [...]
    // Add your facts/evidences here, e.g.:
    Triple::Ptr wme(new Triple("<a1>", "<on>", "<a0>"));
    AssertedEvidence::Ptr evidence(new AssertedEvidence("fact-group-1"));

    reasoner.addEvidence(wme, evidence);
    // [...]
    
    reasoner.performInference();
    
    save(reasoner.net(), "blocksworld.dot");

    return 0;
}
```

> Note: I've left out the checks on "type block" etc. in the first two rules
since the resulting network would be hard to visualize, and it is not really
needed in this very artificial example.

More on the syntax of the rules, and where the multiplication operator came from
can be found in the next sections. But first of all, this is what the network
that the rule parser creates for you looks like, after adding some data and
performing the inference:

![Blocksworld network](img/blocksworld.dot.png)

A smaller but just as expressive example can be found in `Blockstower.cpp`,
a scenario on which only the "on" relation of blocks is given and we want to
infer the level of each block. Therefore we specify two rules: One that matches
all blocks that are **not** known to be standing on another one, for which we
assume "level 0", and one rule to infer that every block is one level above the
block it is standing on:

```
[AtTheBottom: (?b <type> <block>), noValue { (?b <on> ?c) }  -> (?b <level> 0)]
[OnAnother:   (?a <on> ?b), (?b <level> ?lb), sum(?la ?lb 1) -> (?a <level> ?la)]
```

The resulting network is seen below:
![Blocktower network](img/blockstower.dot.png)

## Register extensions

The rule parser is extensible, so you can write your own alpha nodes and
builtins, name them and use them in your rules. To make the rule parser
recognize them you will have to register them before parsing. Some utility
and math builtins are registered automatically in the constructor of the parser,
and you can do the same:
```c++
    // e.g.
    parser.registerNodeBuilder<TripleConditionBuilder>();
```
This creates a new `TripleConditionBuilder` instance and adds it to the parser.
In this case it is the capability to write `(?s ?p ?o)` and the like to match
rdf triples. More on this topic in
[How to extend it](<./How to extend the reasoner>).

> Note: Since rdf triple are my first choice for handling semantic data and the
first things the reasoner could process, they are the default check to use. If
you want to check different datatypes or use builtins you need to spefify their
respective identifier before the braces, e.g. `sum(?la ?lb 1)`.

## Register a callback

If you want to react to every change of the knowledge base, i.e. every ASSERT
and RETRACT of a WME, you can register a callback function at the reasoner.
E.g. if you want to count the difference between the number of asserts and
retracts, like I do in some test cases, you can do the following:
```c++
int cnt = 0;
auto counter = [&cnt](WME::Ptr wme, rete::PropagationFlag flag)
{
    if (flag == rete::ASSERT) ++cnt;
    else if (flag == rete::RETRACT) --cnt;
};

reasoner.setCallback(counter);
```

> Note: There can only be one callback, and it will never (TODO: Really?)
get UPDATE flags.
UPDATEs refer to WMEs changes from the outside of the system and affect rule
activations, but on execution of an agenda item flagged for "UPDATE", the old
result is retracted and the newly computed one asserted. No "UPDATE" of an
inferred WME.

## Explaining inferred knowledge

As explained previously, the reasoner keeps track of the origins of the WMEs it
holds, which allows it to present exactly this information to the user, and
thus "explain" a given WME. All you need to do this is to get the reasoners
inference state and use an `ExplanationVisitor`. The method
`InferenceState::traverseExplanation(WME::Ptr, ExplanationVisitor&)` traverses
every fact and evidence in a breadth-first search, making sure that all WMEs in
layer `n` are visited before the first evidence in layer `n+1`.

```c++
// after reasoner.performInference():
WME::Ptr toExplain; // Whatever you want to be explained
rete::ExplanationToDotVisitor visitor;
reasoner.getCurrentState().traverseExplanation(toExplain, visitor);

std::ofstream dotFile("explanation.dot");
dotFile << visitor.str();
dotFile.close();
```

The `ExplanationToDotVisitor::str(VizSettings)` method allows setting a few
parameters to influence the visualization:

- `NONE` (default)
- `FORCE_LOWEST_RANK` forces nodes to be drawn in the order of their appearance
(leftmost, closest to the WME to explain).
- `HIDE_RANK_NODES` hide the nodes inserted when using `FORCE_LOWEST_RANK`
- `EDGE_FORCE_HEAD_EAST` forces edges to end on the right side of a node
- `EDGE_FORCE_TAIL_WEST` forces edges to start on the left side of a node
- `TOP_DOWN` draws the inference graph top down, instead of right-to-left.

With `ExplanationToDotVisitor::setMaxDepth(size_t depth)` you can set the
maximum depth of the explanation to visualize (before calling 
`InferenceState::traverseExplanation`!), `0` meaning no limit.

Let us take a look at the blockstower example from the beginning of this chapter
again. Assume you see this inferred triple `(a4 <level> 4.000000)` and wonder
how the reasoner came to this conclusion.  To get an explanation you can do the
following:

```c++
#inculde <rete-reasoner/ExplanationToDotVisitor.hpp>
// [...]

// after reasoner.performInference():
rete::ExplanationToDotVisitor visitor;
WME::Ptr toExplain(new Triple("a4", "<level>", "4.000000"));
reasoner.getCurrentState().traverseExplanation(toExplain, visitor);

std::ofstream towerExplanation("towerExplanation.dot");
towerExplanation << visitor.str(rete::ExplanationToDotVisitor::FORCE_LOWEST_RANK);
towerExplanation.close();
```

> Note: Using a `new Triple(...)` works since triples are defined equal if their
contents match. This is okay since they are immutable, and also prevents the
reasoner from inferring the same fact multiple times (without tracking evidences
properly, but creating multiple instances).

The resulting explanation can be seen here:
![tower explanation](img/towerExplanation.dot.png)

> Note: The occurrence of the term `level` in both the triples and the
topmost box-shaped nodes in the graph is a coincidence. They are not related. 
The rectangular nodes are just helper nodes inserted solely for visualization
purposes.

If we limit the depth of the explanation we get:
![tower explanation limited](img/towerExplanation_limited.dot.png)

Elliptical nodes are asserted or inferred facts (e.g. `(a4 <on> a3)`) or the
results of a builtin (e.g. `(TupleWME(4.000000))` is the result of the
`sum(?la ?lb 1)` condition in the `OnAnother` rule). The one with a
double-border is the WME you asked the reasoner to explain. Grey, hexagonal
nodes represent the application of one effect of a rule. The WMEs to the right
of it (incoming arrows) constitute the token, the match of facts and
computations needed to activate the rule. So `OnAnother[0]` is the application
of the first effect of the `OnAnother` rule. All WMEs needed for the rule
activation are linked to the effect, even if some of them were not directly
used in the effect -- in the end, the effect would not have been triggered if
any of the WMEs were missing. The grey, diamond shaped nodes are
assertion-evidences which do not need to be explained any further, as they were
given to the reasoner as raw, basic facts to work with.


## Rule syntax

Since constructing the network manually is quite a tedious and complicated task
it is advised to use a easy to understand rule syntax and a parser to construct
the network from it. The following is a simplified description of the main parts
of the syntax:
```
prefixname  ::= alphanum+
prefixdef   ::= '@PREFIX' prefixname ':' iriref
prefixeduri ::= prefixname ':' alphanum+
variable 	::= '?' alphanum+

subject   ::= variable | iriref | blank_node_label
predicate ::= variable | iriref
object    ::= variable | iriref | blank_node_label | literal

argument  	::= quotedString | number | variable;
builtinName ::= alphanum+ (':' alphanum+)?
builtin 	::= builtinName '(' argument* ')'

triple    ::= '(' subject predicate object ')'

precondition ::= triple | genericAlphaCondition | builtin | noValueGroup

negation     ::= 'noValue' | 'no' | 'novalue'
noValueGroup ::= negation '{' precondition (',' precondition)* '}'

alphaConditionName    ::= (alphanum | '<' | '>')+
genericAlphaCondition ::= alphaConditionName '(' argument* ')'

effectName ::= alphanum+
genericEffect ::= effectName '(' argument* ')'
effect 		 ::= triple | genericEffect

rulename ::= alphanum+ ':'
rule   ::= '[' rulename? precondition (',' precondition)* '->' effect (',' effect)* ']'
rules  ::= prefixdef* rule+
```

> The complete grammar can be found in `RuleGrammar.hpp`, which includes syntax
for quoted strings, numbers, and the like. Sorry, but **there will be bugs**.

Basically, rules are written in square brackets and contain a list of
preconditions and effects, separated by  `->`. There must be at least one
precondition and one effect per rule, multiple conditions/effects are comma
separated. Rules start with an optional alphanumeric name and a colon.

## Special features

There are a few features and special cases that are worth noting explicitely.

### URI prefix definitions

To shorten the URIs in your rules for RDF based reasoning you may specify
prefixes, e.g.:
```
@PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

[rule1: (?a rdfs:subClassOf ?b),
        (?b rdfs:subClassOf ?c)
        ->
        (?a rdfs:subClassOf ?c)]
```
is equivalent to:
```
[rule1: (?a <http://www.w3.org/2000/01/rdf-schema#subClassOf> ?b),
    	(?b <http://www.w3.org/2000/01/rdf-schema#subClassOf> ?c)
    	->
    	(?a <http://www.w3.org/2000/01/rdf-schema#subClassOf> ?c)]
```
> Note: In many of the examples given I do not use prefixes, but simply shorten
everything to the smallest pattern the parser allows -- which are not valid URIs,
but that is not relevant for the examples, and neither for the reasoning.

### "Negation" with 'noValue{...}' 

Parts of your conditions can be "negated" using a `noValue`-construction:
Group the conditions using curly brackets prefixed with `noValue`. E.g., to
check if there is no red car on a parking lot:
```
[noRedCars:
    (?p <type> <parkinglot>),
    noValue {
        (?car <type> <car>),
        (?car <on> ?p),
        (?car <color> <red>) 
    }
    ->
    ...]
```
You can also nest these groups, e.g. to check if there is *no* car on the
parking lot that is *not* red, thus activating the rule when all cars on the parking lot are red (or there is no car at all):
```
[noNotRedCar:
    (?p <type> <parkinglot>),
    noValue {
        (?car <type> <car>,
        (?car <on> ?p),
        noValue { 
            (?car <color> <red>) 
        }
    }
    ->
    ...]
```
Meaning: _"for every parkinglot for which there is no car on it that is not known
to be red, do ..."_.

During construction of a network, these `noValue` groups are first treated as if
they were just regular conditions, without the `noValue` modifier. The 
"negation" is then created by adding a NoValue node that is connected to the
start and the end of the group and only passes those tokens from its left
parent that are not part of any match in its right parent, which holds the
matches for the pattern including the conditions from the `noValue` group.

Be aware that free variables in the `noValue` group do not get bound, as there
is obviously _noValue_ to bind them to, by construction.

### Submatch-Grouping

So far, rules can only refer to singular data values. A single triple here, a
single geometry there. But sometimes you might have the need to write a rule
which inspects a group of triples or geometries, a group of sub-matches.

Assume e.g. that you represent teams, players and their scores in a triple
format and want to infer the score of a team as the sum of the scores of the
team's players. In case you know exactly how many players are in a team, you can
write something like this:
```
# Annoying. Inflexible. :(
[teamScore:
    (?team <type> <Team>),
    (?team <player1> ?p1), (?p1 <score> ?s1),
    (?team <player2> ?p2), (?p2 <score> ?s2),
    ...
    sum(?total ?s1 ?s2 ...)
    ->
    (?team <score> ?total)]
```
But this is really convoluted and not very flexible.
Instead, what we want to do is find all the players and their scores, group them
by their team, and compute the sum of their scores. To group sub-matches
together you can use the `GROUP BY (?var1 ?var2 ...)` syntax. This adds a node
which collects all matches so far and puts them into bins where all specified
variables have the same value. Now you also need a builtin to work with such a
group, in this case it is `SumBulk(?result ?groupedVariable)`:
```
[teamScore:
    (?team <type> <Team>),
    (?player <inTeam> ?team),
    (?player <score> ?score),
    GROUP BY (?team),
    SumBulk(?total ?score)
    ->
    (?team <score> ?total)]
```

### Builtins

In the previous section we already took a look at some builtins -- namely `sum`
and `SumBulk` -- without having them properly introduced, yet.

Builtins are small operations that can be executed on a part-match in the rete
network, but in contrast to the join nodes do not need an additional WME from
an alpha memory. So they are beta nodes with only the left side connected to
a parent beta memory. They are used to take the values that are already present
and compute new ones to be added to the match for later use in other checks or
effects, or implement some checks on their own. There are only a few examples
implemented for now:

- `sum(?result ?a ?b ...)` sums all values and stores the result in the first
variable.
- `mul(?result ?a ?b ...)` multiplies all values and stores the result in the
first variable.
- `div(?result ?a ?b)` computes `?result = ?a / ?b`.
- The comparison builtins try to compare two values as numbers and fall back to
string comparison if not possible. They do not create a result but simply
implement these checks:
    - `LT(?a ?b)  :  ?a  <  ?b`
    - `LE(?a ?b)  :  ?a  <= ?b`
    - `EQ(?a ?b)  :  ?a  == ?b`
    - `NEQ(?a ?b) :  ?a  != ?b`
    - `GE(?a ?b)  :  ?a  >= ?b`
    - `GT(?a ?b)  :  ?a  >  ?b`
- `print(?val1 ?val2 ...) -> ...` (condition) prints the given values to
  `std::cout`. Can also be used with variable referring to groups created by
  `GROUP BY`.
- `... -> print(?val1 ?val2 ...)` (effect) prints the given values to
  `std::cout`. Also adds if an ADD, a RETRACT or an UPDATE happened.

- `SumBulk(?result ?groupedVar)`, `MulBulk(?result ?groupedVar)` sum/multiply
  all values referred to by ?groupedVar which points into a collection created
  by `GROUP BY`.
- `count(?result ?someGroupedVar)` binds `?result` to the number of entries in
  the group to which `?someGroupedVar` refers.
- `makeSkolem(?result ?val1 ?val2 ...)` creates an identifier from the provided
  values.

### Creating new semantic instances

Sometimes you will not only want to extend the properties of existing semantic
entities, but also add new ones through rules. And you will have to create a
name, an IRI for your new triples, and wonder: How? This identifier will need to
have a few properties:
- It must be compatible with triples, a valid resource
- It must be unique in that it does not collide with the identifiers created for
  other matches
- It should be reconstructible, to refer to it from other rules if so desired

For this purpose there is the builtin `makeSkolem`, which is designed to solve
exactly this problem. The technical implementation is quite simple: It first
interprets all given values as strings and concatenates them. The result is then
hashed (md5) and prefixed with `_b:`. This way you can add in as many parameters
as you need to make the result unique, but also reconstruct it when the same
parameters are known.

E.g., suppose you have a set of colors and want to generate a set of
configuration options with a primary and a secondary color:
```
[createOptions:
    (?c1 <type> <Color>),
    (?c2 <type> <Color>),
    makeSkolem(?s ?c1 ?c2 "option")
    ->
    (?s <type> <Option>),
    (?s <primary> ?c1),
    (?s <secondary> ?c2)]
```


## Efficient rule design

When designing your own rules, you should be aware of how they get evaluated and
how to optimize the process. The main point to focus on is that the rules are
constructed from left to right, and that this is also the order of evaluation
of the conditions and consequences inside the rule -- but you should not make
assumptions on the evaluation of the rules themselves. The nodes that describe
the conditions are shared between the rules.

What does this mean for efficient rule design?

1. Avoid unconditional joins: Every time you introduce a condition without any
previously used variables you create an unconditional join, which can be quite
costly, as it create matches from the cross-product of the two sets of
sub-matches.
1. If you implement builtins that do a lot of processing you might want to place
them at the end of a rule (if possible), so that they only get evaluated when a
lot of other conditions already match and the chance for a complete match is
high.
1. When multiple rules use the same conditions, make sure they are in the same
order and at the start of the rule! Only then can the parser reuse the existing
nodes during the construction of the rete network.

I have no good example for the first point yet, but it should be plausible to
start with the most restricting conditions to reduce the number of sub-matches
as fast as possible to avoid unnecessary checks. The second point should be
obvious, too. So, let us take a look at number three, and the
`GoodAndBadRules.cpp` example:

```c++
int main()
{
    RuleParser p;
    Reasoner reasoner;

    /**
        Bad rule design! The first two conditions in the second rule are swapped, 
        so a different join node will be created, the sub-network duplicated.
    */
    p.parseRules(
        "[(?a <foo> ?b), (?b <bar> ?c), (?c <baz> ?d) -> (?a <foobaz> ?d)]"
        "[(?b <bar> ?c), (?a <foo> ?b), (?c <zab> ?d) -> (?a <foozab> ?d)]",
        reasoner.net()
    );

    save(reasoner.net(), "badRules.dot");

    // -----

    RuleParser p2;
    Reasoner reasoner2;

    /**
        Good rule design: The first two conditions match in the two rules, so this 
        subnetwork is reused.
    */
    p2.parseRules(
        "[(?a <foo> ?b), (?b <bar> ?c), (?c <baz> ?d) -> (?a <foobaz> ?d)]"
        "[(?a <foo> ?b), (?b <bar> ?c), (?c <zab> ?d) -> (?a <foozab> ?d)]",
        reasoner2.net()
    );

    save(reasoner2.net(), "goodRules.dot");

    return 0;
}
```

This code creates two networks with two rules, where only the third condition
is different, and one case the first two conditions are swapped in the second
rule. The resulting networks look quite different:

![bad rules](img/badRules.dot.png)

![good rules](img/goodRules.dot.png)

I think you can recognize which network is more efficient. :slightly_smiling_face:
