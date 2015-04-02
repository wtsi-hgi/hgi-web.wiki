# On RESTfulness

1. [Hypermedia](Hypermedia)
2. [Modelling the Graph](REST)
3. hypr: A Hypermedia Type
4. [Procedural-Graph Interface](PGI)

# hypr: A Hypermedia Type

Note that this is non-normative and has evolved from an earlier
iteration of this paper, which provides the motivation for a new format
and takes stock of the mechanisms that are available, the design
constraints that have been imposed and the system that ultimately needs
to be modelled.

To summarise:

* We wish to represent an information system on a connected graph in a
  self-describing way.

* We get a lot for free just off the back of HTTP[1] and the RESTful
  architecture[2]; this should be exploited to the fullest extent to
  avoid duplication of effort.

* We strive for simplicity and regularity in our representation, using
  progressive enhancement and type inference as means to specificity and
  precision, where needed.

* Serialisation will be offered only as a JSON[3] derivative. (Other
  serialisations, such as XML, would be possible, but are not deemed to
  be worth the effort.)

Once matured, a formal specification will be written and registered with
the IANA, initially using the media type `application/vnd.hypr`.

## General Structure

The general structure of a hypr document will be to bisect a vertex's
representation into its edges and state. Edges are defined simply as
key-value pairs, where the key denotes the link relation associated with
IRI(s) as values. Likewise, state is a key-value store which comes with
optional type definitions and semantics for linking.

Throughout the following definitions, ABNF[4] will be used to describe
the grammar. Such definitions are not to be taken strictly, in the sense
of whitespace invariance, character literals and undefined implications
or derivations from host grammars (these are described within angle
brackets).

For the purposes of linking, IRIs are assumed and URI templates[5] --
lifted on to IRIs -- are employed to denote parameterised edges. For
convention's sake, these are defined as follows:

```abnf
json-iri          = <JSON serialised IRI string>

json-iri-template = <JSON serialised IRI template string>
```

Thus we have the following general structure:

```abnf
vertex = "{" edges [ "," state ] "}"
```

Note that state can be omitted for the sake of providing a minimal
representation for symlinking.

### Edges

A vertex must have at least a loop (link to self). Otherwise, edges may
be arbitrary. Although, as discussed later, some link relations have
semantic meaning within hypr documents:

```abnf
edges      = DQUOTE edge-id DQUOTE ":" edge-hash

edge-id    = "links"

edge-hash  = "{"
               self-link 
               *( "," state-link )
               [ "," colln-link ]
               *( "," rel-link )
             "}"

self-link  = DQUOTE "self" DQUOTE ":" json-iri

state-link = DQUOTE state-key DQUOTE ":" json-iri

state-ley  = <JSON key matching state key>

colln-link = DQUOTE colln-key DQUOTE ":" json-iri-template

colln-key  = <JSON key matching state's collection key>

rel-link   = DQUOTE relation DQUOTE ":"
             ( json-iri / "[" json-iri 0*( "," json-iri ) "]" )

relation   = <JSON hash key>
```

Note that while we refer to vertices' edges at a technical level, the
format calls them "links" for familiarity's sake.

When a vertex's loop differs from the request IRI, this should indicate
a symbolic link to the server. How the server responds to this
inconsistency is implementation dependant, however ultimately the
representation response should be that of the loop IRI. This can be done
via an HTTP `302 Found` redirect, or by simply supplanting the terminal
vertex's representation in the same hop. Any state data or non-loops in
a symlink vertex should be ignored.

Otherwise, there are three classes of relation-IRI pair:

* State links are associated by their relation name with arbitrary keys
  within the vertex's state. This allows arbitrary linking of state
  elements.

* A vertex may have at most one collection associated with it. This is
  defined both as a link relation and matching state element, by key.
  This differs from the above in that the IRI must be templated and,
  providing the collection is mutable, infers the locus of `POST`.

* Beyond these, arbitrary pairs can be defined, with the restriction on
  a single IRI per relation lifted. Note, however, that there are three
  reserved relations, discussed later: `docs`, `view` and `contract`.
  Otherwise, how relations are to be interpreted is application
  dependant.

Note, for the latter, multiple edges under a particular link relation
ought to be unique. This isn't mandated by the specification, but should
be enforced by any implementation.

### State

Vertex state is represented as a key-value store. At its simplest, keys
are just associated with values. However, a variety of type level
annotations can be augmented to enforce stronger guarantees.

```abnf
state        = DQUOTE state-id DQUOTE ":" state-hash

state-id     = "state"

state-hash   = "{" element 0*( "," element ) "}"

element      = DQUOTE state-key DQUOTE ":" element-data

state-key    = <JSON hash key>

element-data = "{"
                 DQUOTE "value" DQUOTE ":" json-value
                 [ "," type-def ]
               "}"

json-value   = <Any valid JSON>
```

Note that the entire state section is optional, but if it exists, it
must contain at least one element. (That is, an empty JSON object is not
valid state.)

An element's value can be arbitrary, but should always match its type
(if present). A state element without a type definition should be
considered immutable and inherit its type from its JSON primitive type.
This is clearly limiting, but allowed. (No syntactic sugar is defined to
collapse the value directly against its parent key; this is so all state
elements have a transparent interface.)

If there is a collection element -- i.e., where the state key matches a
link relation with a templated IRI -- then its value must be a
(potentially empty) JSON array of valid/existing entities per its
template. For example:

```json
{
  "links": {
    "self":       "/people",
    "collection": "/people/{id}"
  },
  "state": {
    "collection": {
      "value": ["foo", "bar", "quux"]
    }
  }
}
```

Here `collection` has been chosen as the collection element key, however
it can be arbitrary and should be chosen to avoid collisions with other
state elements while, ideally, remaining meaningful.

Thus collections are minimally embedded into vertices, insofar as only
enough information is present to be able to dereference (and, discussed
later, create) items.

#### Type Definitions

*TODO*

```abnf

```

JSON provides only a handful of primitive types: null, strings, numbers
and Booleans; with syntax for arrays (indexed collections) and objects
(hashed collections). To meet the complexity of our typing system, we
must therefore overload what we have by subtyping (parameterising)
wherever necessary:

Primitive   | JSON Primitive | Subtypes
----------- | -------------- | -----------------------------------------
Bottom      | `null`         | 
Textual     | `text`         | pattern
Numeric     | `number`       | Z, Q, R, C; range
Temporal    | `text`         | datetime
Logical     | `bool`         |
Enumeration | obj            |
Raw         | `text`         | content type + encoding

<!--
fallback value
reference type (i.e., by IRI)
-->

### Programmatic Contracts

Programmatic precondition contracts can be specified on each vertex by
using the `contract` link relation and supplying the IRI(s) to the code
(there is no facility to inline the code within the representation), per
the Fielding constraint of "Code on Demand". There is no presumption on
the language (i.e., JavaScript is not mandated) or mechanisms it employs
to specify contracts for the client to execute. Despite this
agnosticism, a common interface is required:

* The contract should be callable, taking the vertex state as its
  first argument.

* The contract should be a predicate and, ideally, also provide a
  channel for signalling errors back to the client.

* If the environment allows it, contracts should be pure functions
  (i.e., not allowing side effects); otherwise, the client should at
  least protect state from manipulation and ideally sandbox all contract
  execution appropriately.

* Multiple contracts per vertex are allowed; in which case, their
  results are conjoined to give the final outcome. (State is immutable,
  per the above, so order doesn't matter.)

* Contracts should be executed after type checking.

* Clients are free to ignore contracts. However, servers are obliged to
  execute them before processing requests. Either way, it is implied
  that the code is the same for both.

For example, if state is passed that includes numeric `height` and
`weight` fields, using JavaScript with CommonJS modules and the "error
first callback" convention, a contract could be coded as follows:

```js
var between = function(x, min, max) {
  return x > min && x < max;
};

module.exports = function(state, callback) {
  var err    = [],
      passed = false,
      bmi;

  // Make sure state is immutable
  // (This should be done by the client, but is here for illustration)
  if (!Object.isFrozen(state)) {
    Object.freeze(state);
  }

  // Reject invalid values
  // (This should be done in type checking)
  if (!between(state.height, 0.5, 2.5) {
    err.push(new Error('Height should be between 0.5 and 2.5m'));
  }

  if (!between(state.weight, 0, 200) {
    err.push(new Error('Weight should be between 0 and 200kg'));
  }

  // Predication on BMI
  // (Comments on the validity of BMI can be forwarded to /dev/null)
  if (!err.length) {
    bmi    = state.height / (state.weight * state.weight);
    passed = between(bmi, 25, 30);

    if (!passed) {
      err.push(new Error('Abnormal BMI'));
    }
  }

  // Return
  callback(passed ? null : err, passed);
};
```

The contract resource would need to signal how a client is to interpret
and execute it within its response. The `Content-Type` header would be
appropriate, providing it can specify the necessary fidelity (e.g.,
`application/javascript` can't currently be parameterised to indicate
CommonJS modules). In the event that such information cannot be
conveyed, service implementers must document their conventions.

### Human Consumption

Of course, while self-describing data -- as far as machines are
concerned -- is the aim, in the context of an API there is some
expectation of human interaction. To facilitate this, two link relations
on a vertex have reserved semantics: `docs` and `view`.

The first specifies references to human readable documentation for each
vertex. This can cover anything that is felt appropriate, but should
probably focus on application semantics at a vertex and state level.
This will enable human agents to more efficiently process and navigate
the API, without having to manually parse raw JSON.

In addition to this, presentation templates can be associated with a
vertex such that its state can be rendered in a more palatable way,
rather than deferring to (or in concert with) the semantics of the
data's type definitions. While this is clearly a cosmetic consideration,
which adds burden on development and maintenance, it would facilitate
customisability and, as UX is *very* important to human users, adoption.

How these resources are represented and interpreted by the clients is
arbitrary and out of the scope of this specification. They are also to
be considered optional and the client is free to ignore them.

(n.b., These links are to be encoded into the representation, rather
than using the `Link` response header, for the sake of encapsulation,
should it be taken out of the context of HTTP.)

## Examples

Minimal:

```json
{
  "links": {
    "self": "/"
  }
}
```

Simple state, with linked data:

```json
{
  "links": {
    "self":    "/people/foo",
    "manager": "/people/bar"
  },
  "state": {
    "name":    "Joe Bloggs",
    "mail":    "j.bloggs@example.com",
    "manager": "President Business"
  }
}
```

Typed state:
*TODO*

```json
{
  "links": {
    "self": XXX
  },
  "state": {
    XXX
  }
}
```

Typed collection, with documentation and subordinate contract:
*TODO*

```json
{
  "links": {
    "self": XXX,
    "docs": XXX
  },
  "state": {
    XXX
  }
}
```

## Acknowledgements

Per the discussion on [hypermedia](Hypermedia), the best ideas from
existing representation formats -- particularly Collection+JSON[XX] --
have been considered in hypr's design. Additional kudos should go to
Leonard Richardson and Mike Amundsen for their book[XX] on the subject.

Discussion and iteration on hypr's specification was aided by my
colleagues in the Human Genetics Informatics team at the Wellcome Trust
Sanger Institute. Specific thanks go to Josh Randall and Irina Colgiu.

Next > [Procedural-Graph Interface](PGI)

## References

1.  Fielding, R. et al (1999)
    [Hypertext Transfer Protocol -- HTTP/1.1](http://tools.ietf.org/rfc/rfc2616.txt);
    IETF RFC2616

2.  Fielding, R. T. (2000)
    [Architectural Styles and the Design of Network-Based Software Architectures](http://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm);
    University of California, Urvine; PhD Thesis

3.  Bray, T. *(ed.)* (2014)
    [The JavaScript Object Notation (JSON) Data Interchange Format](http://tools.ietf.org/rfc/rfc7159.txt);
    IETF RFC7159

4.  Crocker, D. *(ed.)* et al (2008)
    [Augmented BNF for Syntax Specifications: ABNF](http://tools.ietf.org/rfc/rfc5234.txt);
    IETF RFC5234

5.  Gregorio, J. et al (2012)
    [URI Template](http://tools.ietf.org/rfc/rfc6570.txt);
    IETF RFC6570

XX. Amundsen, M. (2013)
    [Collection+JSON - Hypermedia Type](http://amundsen.com/media-types/collection/)

XX. Richardson, L. et al (2013)
    RESTful Web APIs;
    Sebastopol, CA: O'Reilly


### OLD STUFF ###

#### Hypermedia Type

Resources typically represent single items or a collection thereof.
Clearly a single item can be represented as a collection of one, so for
the sake of homogeneity, all state will initially be thought of as part
of a collection. This opens a question, hinted at earlier: Should state
specific edges be encoded with respect to the resource, or remain local
to its respective state?

That is, using a pseudo formal grammar:

    ALL LINKS, (STATE, STATE, ...)

...versus (noting that state may not have any associated links):

    GLOBAL LINKS, ((LOCAL LINKS, STATE), ...)
    
The latter model prevents any pollution of the resource links, which
would result in clashes or ambiguity if collected together per the first
model. Similarly, it keeps state specific links physically close to the
state which it's relevant to, which improves comprehension. Moreover,
the former model exhibits a somewhat recursive structure, which adds a
dimension of expressiveness.

This can thus be encoded into ABNF[14]:

```abnf
vertex     = "{" links [ "," state ] "}"

links      = DQUOTE link-key DQUOTE ":" link-hash

link-key   = "links"

link-hash  = "{" self-link 0*( "," rel-link ) "}"

self-link  = DQUOTE "self" DQUOTE ":" json-iri

rel-link   = DQUOTE relation DQUOTE ":"
             ( json-iri / "[" json-iri 0*( "," json-iri ) "]" )

json-iri   = DQUOTE iri QUOTE

state      = DQUOTE state-key DQUOTE ":"
             ( state-hash / "[" [ vertex 0*( "," vertex ) ] "]" )

state-key  = "state"

state-hash = "{" kv-pair 0*( "," kv-pair ) "}"

kv-pair    = DQUOTE key DQUOTE ":" json-value
```


Furthermore, the following is to be noted:

* By allowing the alternation between state and a (potentially empty)
  array of subvertices, the initial design need for a "collection of
  one" is removed. (Note that it is implied that subvertices should
  mirror their top-level representation, but there is no compunction for
  completeness. For example, a collection could -- and probably should
  -- contain summarised representations.)

#### Protocol Semantics

As mentioned, the response from an `OPTIONS` request can do more than
supply an `Allow` header. The specification[17,18] allows for an
arbitrary response body, provided the appropriate fields associated with
a non-trivial body are present. This mechanism can be used to convey a
contractual interface for any given resource. 



The spectrum of allowed methods is already encoded in the `Allow`
header. Some of these don't expect (or accept) a request body: `GET`,
`HEAD`, `OPTIONS` and `DELETE`. Thus there is no need to encode this
explicitly. Moreover, the semantics (potency) of each method are well

defined, as are those of the HTTP response status codes. 
This leaves us with the non-trivial (i.e., not deleting) manipulation of
state and links:

* Links (that is, edges from the resource vertex) should be manipulated
  using the `LINK` and `UNLINK`[19] methods. It is up to the server
  implementation to update the vertex's representation appropriately.
  (Note that links of subvertices cannot be changed directly, but all
  subvertices should be dereferencable via their `self` link and can
  thus be manipulated therein.)

* Edges that are dependant upon state should not be manipulated using
  `LINK` and `UNLINK`, but ought to be derived by the server upon
  respective state manipulations. (As such, server implementations are
  not obliged to perform the counterpart of deriving state from link
  manipulations, so clients should not rely on such functionality.)

* State manipulations can be performed using the `PUT` and `POST`
  methods (`PATCH`[20] on *simple* state objects may optionally be
  supported by server implementations). The semantics of `POST` assert
  the creation of a new subordinate to the requested IRI (i.e., create a
  new item in a collection), while `PUT` is an upsert on the requested
  IRI (i.e., create/update an item).

From this, it follows that only state schemata need be represented by
contracts. Due to the subordinacy of the client, it is only able to
enforce preconditions and, to a lesser extent, invariants. An invariant
contract can only be enforced insofar as direct manipulation is
concerned; this effectively aligns its function with the precondition
contract, with potential hints at indirect state change.

<!-- While
postconditions are out of scope, HTTP response status codes are
sufficiently variegated that the client can at least deduce the nature
of any contract violation.
-->

In most instances, it is clear that a vertex should only ever accept
`PUT` or `POST`, exclusively. However, in the case of a stateful
collection -- which is advised to be encoded as simple state with
collection data optionally embedded, for representation's sake -- the
vertex could legitimately respond to both (i.e., `PUT` corresponds to
manipulations on vertex state, while `POST` represents appendage of
vertices to the collection.) To that end, the HTTP method ought to be
represented whenever there is ambiguity.

Note that, as an additional benefit, suitable schemata representation
could aid a client in generating an appropriate user interface. For
example, if `age` state is defined to be an integer between 0 and 120,
the client could render a slider widget rather than a plain text input.
As such, this makes the metadata more relevant to other methods (e.g.,
`GET`) for presentation purposes.

For the representation, the same syntax as proposed above can be
employed, with some addition semantics imposed to serve the purpose of
describing contacts:

A minimal contract for resources that allow state manipulation should be
a minimal representation per the defined grammar (i.e., a `links`
section with a `self` link). This is completely vacuous insofar as it
provides no information about a resource's state, but is relevant for
stateless resources.

To provide minimal information on a resource's state, the `state`
section ought to enumerate each state key with a type definition:

```abnf
type-def    = "{"
                label
                [ "," datatype ]
                [ "," default ]
                [ "," required ]
                [ "," read-only ]
                *( "," extension )
              "}"

label       = DQUOTE label-key DQUOTE ":" json-string

label-key   = "label"

datatype    = DQUOTE type-key DQUOTE ":"
              ( DQUOTE ( "text" / "number" / "bool" ) DQUOTE / enum )

type-key    = "type"

enum        = "{" kv-pair 0*( "," kv-pair ) "}"

kv-pair     = DQUOTE key DQUOTE ":" json-string

default     = DQUOTE def-key DQUOTE ":" json-value

def-key     = "default"

required    = DQUOTE reqd-key DQUOTE ":" json-bool

reqd-key    = "required"

read-only   = DQUOTE ro-key DQUOTE ":" json-bool

ro-key      = "readOnly"

extension   = DQUOTE ext-key DQUOTE ":" json-value

json-string = DQUOTE string DQUOTE

json-bool   = "true" / "false"
```

This specification allows for any number of extension fields (the
registration, semantics and consumption of which are a digression for
another day!) Extensions should be used to enhance the functionality of
the existing grammar; but it is important to remember that ad hoc
extensions growing into an unbounded space could easily become
unmaintainable and detract from the key tenet of simplicity, so should
not be abused. That notwithstanding, example extensions include:

* A subtyping extension could be used to give more meaning to JSON's
  minimal types (e.g., "text" could be augmented with a "datetime"
  subtype, etc.).

* Range or pattern matching extensions could be used to provide minimal
  validation mechanisms.

Thus, a minimal type definition consists of a simple label that
concisely describes the field (cf. HTML's `label` element). In addition
to this, a simple datatype -- string, numeric, Boolean or key-value
enumeration -- can be optionally provided (defaults to string), as can
its default value (matching the datatype; defaulting to `null`), the
condition of its requirement (default optional), write permission
(default writeable) and extensions.

(Note that something cannot be required *and* read-only! Moreover, it is
implied that read-only elements must be handled by the server, whether
creating a new resource or updating an existing one, and could thus be
seen as part of the invariant contract.)

For example, on simple state (i.e., `PUT` potentially allowed):

```json
{
  "links": {
    "self": "/"
  },
  "state": {
    "id": {
      "label":    "ID",    
      "readOnly": true
    },
    "name": {
      "label":    "Name",  
      "required": true
    },
    "age": {
      "label": "Age",
      "type":  "number"
    },
    "gender": {
      "label": "Gender", 
      "type": {
        "m": "Male", 
        "f": "Female"
      }
    },
    "dexterity": {
      "label":   "Right Handed",
      "type":    "bool",
      "default": true
    },
    "tagline": {
      "label": "Write something about yourself"
    }
  }
}
```

On a simple collection (i.e., `POST` but not `PUT` allowed):

```json
{
  "links": {
    "self": "/"
  },
  "state": {
    "id": {
      "label":    "Index",
      "type":     "number",
      "readOnly": true
    },
    "name": {
      "label":    "Name",
      "required": true
    }
  }
}
```

Note that the type definition grammar only supports atomic datatypes and
provides no support for collections. To resolve this, if any key in the
`state` section happens to be an embedded vertex, using this schema
representation, this is to be interpreted as a homogeneous collection of
that type. If the resource allows both `POST` and `PUT`, then that will
be construed as defining subvertices (in which case, the key name
doesn't matter and so can be chosen not to conflict with genuine state
keys), otherwise (i.e., just `PUT`) it will be considered to be an
embedded collection.

For example, the schema for a genuinely stateful collection (i.e., where
subvertices are in a different class than the resource, hence allowing
both `POST` and `PUT`) could be represented as follows:

```json
{
  "links": {
    "self": "/building/hq"
  },
  "state": {
    "name": {
      "label":    "Building Name",
      "required": true
    },
    "address": {
      "label":    "Address"
    },
    "rooms": {
      "links": {
        "self": "/building/hq/{name}"
      },
      "state": {
        "name": {
          "label":    "Room ID",
          "required": true
        },
        "capacity": {
          "label":    "Capacity",
          "type":     "number",
          "required": true
        },
        "projector": {
          "label":    "Projector Available",
          "type":     "bool",
          "default":  false
        }
      }
    }
  }
}
```

Note that, in these cases, the type definition for the resource can be
shared with the subvertices. As such, the `self` link for the subvertex
schema must be parameterised[21]; this, with the `Allow` values, also
provides another hint that the resource represents a genuine collection.
One could envision a chain of such nested representations to define
collections of collections, etc.
