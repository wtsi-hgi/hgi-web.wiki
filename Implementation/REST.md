# On RESTfulness

A true RESTful API must satisfy the Fielding constraints[1], but in
practice these seem to have imposed a high engineering barrier to entry.
Anecdotally, this -- with the marketing industry behind it -- could
partly explain the abuse of the term coming to mean something like "JSON
(or XML) over HTTP".

This "quasi-RESTfulness" has been seen as an iterative step towards true
RESTfulness[2], whereby API developers currently understand the concept
of resources and, increasingly, the constraints of HTTP verb semantics.
However, the HATEOAS (hypermedia as the engine of application state)
constraint has struggled to gain widespread adoption.

Why is this? While HATEOAS isn't a particularly "friendly" term, it is
conceptually very simple and, importantly, familiar insofar as it can be
seen as a generalisation of linking within traditional web pages (i.e.,
HTML's anchor element). In this author's view, the connected graph model
manifested by hypermedia is established lore and isn't the reason for
the lack of traction.

Could it therefore be due to the mechanism for embedding application
semantics? Again, while not *as* widely used, using link relations is
both simple and precedent from traditional HTML usage. The only
potential point of friction is that of standardisation and usage: The
IANA registry for link relations[3] is very bare, to such a degree that
one is forced to define application specific relation types. Given the
average developer's propensity for creativity, the only issue here would
be one of standardisation.

Whilst any decent developer will care about standardisation, it's clear
that standards don't materialise from the ether. Furthermore, good
developers are wont to hack! This, too, therefore is not the root cause.

It is this author's belief that the hesitance towards true RESTfulness
is thus not one borne from a lack of understanding (although
misinformation has its part to play). It is mostly the practical
problems associated with tooling and, importantly, mechanisms for
encoding the graph in the first place.

(It should also be noted that creating an API over an information graph,
per the RESTful model, is out of sorts with the usual RPC paradigm
followed by traditional APIs. This, too, probably accounts for a lot of
misunderstanding in this space.)

## Hypermedia Type

JSON is popular because it is simple, very lightweight and can be easily
consumed by JavaScript, which the majority of web API client logic is
ultimately implemented in due to its incumbency in the browser space.
However, JSON is ostensibly *not* a hypermedia format and, as such, a
lot of the technical discussion around HATEOAS derives from this
impedance mismatch.

The standard resolution is to "hack" special hypermedia properties into
JSON documents, but many solutions are either lacking or overly
complicated. A less common, but increasingly popular solution -- used on
its own, or in conjunction with the former -- is to use the HTTP `Link`
response header to associate the resource (e.g., in plain JSON) with
another (or several others) that describes its schema. This approach
comes with the potential for very fine fidelity, but at the cost of
maintenance and, presuming links are to be dereferenced, extraneous HTTP
requests (or caching).

The experience from these attempts can be used to prioritise constraints
on an appropriate mechanism that is either already available or needs to
be developed:

* The data format must have minimal friction against adoption by both
  client *and* server developers. Given the popularity of JSON, this
  realistically means a JSON-derivative with the barest of augmentation.

* The data format should allow arbitrary linking of any data element,
  with a link relation defining its application semantics, per
  RFC5988[4].

* Protocol semantics (i.e., HTTP verbs) should be associated with all
  resources.

* Human readable (the above are all to be considered machine readable) 
  documentation can be associated with resources.

* HTTP requests should be kept to a minimum (i.e., dereferencing IRIs on
  an, at most, needs be basis).

### A Note on (X)HTML and XML

To a degree, traditional HTML satisfies most of the above constraints.
It only really falls down in two aspects:

1. Only the `GET` and `POST` protocol semantics, between resources, can
   be encoded. This is rather limited and has led to an overloading of
   the `POST` method.

2. HTML comes with a lot of unnecessary baggage that isn't required by
   an API, but is eminently useful for human-readable hypermedia (its
   original intention). As such, there is more friction imposed on the
   developer to either generate or parse this both economically and
   consistently.

Given these actually quite minor failings, it is reasonable for a
RESTful web API to support HTML output (e.g., if that's all a client
will accept) for read-only consumption.

XML resolves the second problem, somewhat, by using a specific and typed
(using DTDs) vocabulary. Arbitrary linking is supported using XLink[5].
While this therefore makes it a worthy candidate for RESTful APIs, it is
out of favour due to its verbosity and the extra machinery required for
parsing. Nonetheless, some effort would be worth pursuing for a modicum
of support.

### Potential Solutions

#### HAL

HAL[6] is a hypermedia type that extends JSON and XML with a handful of
special properties to facilitate linking and link relations.

Specifically, each resource (state) comes with a set of links indexed by
their relation, and optional embedded state (following the same
pattern). This affords an arbitrarily nested structure of state with
associated links.

While minimalistic, HAL lacks any mechanism for specifying protocol
semantics on links, deferring instead to human readable documentation.
Moreover, its semi-nested structure imposes an odd semantic credence on
the head resource.

#### Siren

Siren[7] takes a more involved approach than HAL, by encoding both links
and actions that can be performed against a resource. In a sense, it
mirrors HTML, with an emphasis on data and relationships, rather than
human readable text.

Importantly, arbitrary protocol semantics (unlike HTML's restriction to
`GET` and `POST`) can be encoded into "actions". The fidelity afforded
by the specification allows one to define the type level details of any
request a resource may accept (much like HTML's `form` elements).

All this comes at the cost of complexity: Both in terms of developer
adoption and interoperability between API deployments and clients.

#### Linked Profiles

Linked profiles[8], via the HTTP `Link` response header, can be used to
encode semantics out-of-band from the resource. The arbitrariness of
what is linked -- presuming it is deferencable, which is not a
requirement of the specification -- gives a huge gamut of augmentation
that can be applied to any resource.

However, at the same time, this places undue burden on developers to
either support the consumption of a deferenced profile, as well as
curating a repository of such profiles, or by hardcoding the semantics
implied by such links.

Some attempts to standardise profile resources have been, or are being
made (e.g., ALPS[9]). However, they have yet to fully crystallise and,
again, don't fully resolve or even address the mechanism's shortcomings.

#### JSON-LD and Hydra

JSON-LD[10] can be seen as a type annotation system on top of standard
JSON. This has the benefit that JSON-LD data can simply be inserted into
existing APIs that serve plain JSON to augment it with both application
semantics and linking, under a particular context.

The standard notion of link relations is somewhat indirect, by virtue of
JSON-LD's identifier annotation implying the relation. Nonetheless, this
is present. Moreover, Hydra[11] can be used in conjunction with JSON-LD
to define additional vocabulary to facilitate protocol semantics and
request templates.

The strength of JSON-LD, with Hydra, is also its weakness: Allowing the
contextualisation to be shimmed into existing data makes for easy
adoption, while maintaining separation of concerns; however, the
resulting circumlocution of data and schema complicates what is,
essentially, a fairly straightforward concept.

(JSON API[12] is very similar to JSON-LD, with Hydra, but seems more
restrictive and opinionated in its design.)

### Discussion

One option would be to draw a line in the sand and just pick a
hypermedia type that fulfils as many design requirements as possible,
accepting any deficiencies as a compromise. This is certainly the most
pragmatic approach, in an engineering sense -- plus, preferably, one
would want to avoid media-type proliferation -- but in this author's
opinion, the proposed solutions (mentioned above, or otherwise) are
lacking. That said, the ideas they suggest are certainly worthwhile and
can be built upon; particularly, those of HAL and JSON-LD.

Let us take stock of the mechanisms that are available, the design
constraints that have been imposed and the system that ultimately needs
to be modelled.

#### State

The ultimate aim of a hypermedia type is to model a connected graph of
information. Each vertex in the graph contains state, which must be
encapsulated, and has edges to other vertices (links). Without loss of
generality, the edges can be thought of as directed; if there's a
bidirectional relationship between any two vertices, the edge can simply
be expressed in each of them. Cycles are certainly permitted in the
graph; including loops (links to self), which are useful when resources
are taken outside the context of HTTP (e.g., stored on disk).

Vertices are uniquely addressable (i.e., referenced) by IRI and are the
only mechanism for encoding the state of the graph; i.e., there is no
facility for storing edge data, so they must be encapsulated into the
vertices themselves.

In the above proposals, edges are stored apropos of nothing; i.e., edges
are associated with vertices and no finer. This is contra to how edges
work in HTML resources, where they can both be associated with the
resource (in the `head` element and `Link` response header) and also
inline, specific to arbitrary data within the vertices (via anchors).
For the purpose of API state, links specific to the resource are clearly
necessary (i.e., the vertex edges); anything at a finer granularity
would be a "nice to have", providing it doesn't introduce complexity.

#### Behaviour; Protocol Semantics

A number of the above proposed solutions (likewise Collection+JSON[13],
which takes this, amongst other things, to its logical conclusion)
encode both protocol semantics *and* some form of templating structure
for the respective HTTP request body (if any). Similarly, other
solutions are often criticised for not explicitly encoding any protocol
semantics.

Thus the question is: How much metadata should a vertex's resource
expose for valid edges' protocol semantics? Given HTTP provides a
mechanism to encode valid request methods on a resource via the
`OPTIONS` method, which should return an `Allow` response header field
and *can* include an arbitrary response body, it seems highly
appropriate to use this to encode protocol semantics per vertex.

Indeed, the `OPTIONS` response body could be utilised to provide a
contractual interface for any particular vertex. Thus, not only does
this beget a clean separation of concerns, but also a degree of type
safety on how vertices are interacted with. All for the cost of just one
extra HTTP request!

#### Application Semantics

A criticism of the quest for full RESTfulness is that a software agent
could not navigate an API graph in a meaningful way without sufficient
intelligence guiding it. Given that present technology cannot fulfil
this requirement, one must defer to human intervention, which therefore
makes the effort of curating a suitably rich graph structure pointless
from the outset.

If the only purpose of a RESTful API is to facilitate fully automatic
clients, then this is a valid concern. However, presenting vertices to
human agents *with* the full gamut of potential interactions and
relations, abstracting away semantics from presentation, is clearly of
utility. Moreover, given a client with a sufficiently rich ontology, it
wouldn't be impossible for it to judiciously explore a given graph with
the intention of fulfilling a specific purpose.

For example, imagine a DSL that maps over a directory service ontology.
A statement such as `manager of foo becomes bar`, applied against an API
entry point, could be interpreted as follows:

* The `manager` keyword is identified in the ontology as having the
  type of `people`, so the client knows it's dealing with HR data.

* A `GET` request to the entry point is made and its response is
  analysed to look for a link with a `people` (or synonymous) relation:
  say, `/people`.

* A `GET` request can now be made on `/people/foo` to retrieve the state
  of the person `foo`; a `manager` link relation is found in `foo`'s
  representation. (While not strictly necessary, a `HEAD` request can
  also be made to `/people/bar` to ensure `bar` dereferences.)

* An `OPTIONS` request is made on `/people/foo` to check that the
  `becomes` keyword -- which is interpreted as an idempotent update
  (i.e., `PUT`) -- can be satisfied and how the request should be
  formatted.

* The `PUT` request is constructed respectfully and submitted to
  `/people/foo`. The client waits for a 2xx status code (e.g., `204 No
  Content`), or otherwise, which is reported back to the user.

The point is, of course, that link relations are key to encoding
application semantics. *How* they are interpreted is outside the scope
of the API itself. (As link relations can be IRIs, one could imagine a
link relation repository, that could act as a client ontology per the
above.)

It should also be noted that, presumably, a RESTful API exposes an
underlying data model from some service and/or persistence layer. A
priori, this can impose a tight coupling with consequential engineering
restraints. Thus careful thought ought to be put into any API's design.

#### Presentation and Documentation

Of course, while self-describing data -- as far as machines are
concerned -- is the aim, some [many?] APIs still ought to be consumable
by human agents. This is where the `Link` HTTP response header field
could be used with more efficacy.

Specifically, human readable documentation for each vertex, its links
and behaviours could be generated and linked. This will enable humans to
more efficiently process and navigate the API, without having to
manually parse raw JSON.

In addition to this, presentation templates can be associated with a
vertex such that its state can be rendered in a more palatable way,
rather than deferring to the semantics of the data's type. While this is
clearly a cosmetic consideration, which adds burden on development and
maintenance, it would facilitate customisability and, as UX is *very*
important to human users, adoption.

### Synthesis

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

For the sake of brevity, the following rules should be understood as
meaning:

* `json-iri` is the JSON[16] serialisation of an `iri` string, an
  internationalised resource identifier[15];

* `relation` is the link relation type, per RFC5988, and can be
  associated with a single IRI or a non-empty array of IRIs;

* `key` is a valid JSON object key, noting that `self` is taken and
  `view` and `docs` are reserved words (see later);

* `json-value` is any valid JSON.

Furthermore, the following is to be noted:

* By allowing the alternation between state and a (potentially empty)
  array of subvertices, the initial design need for a "collection of
  one" is removed. (Note that it is implied that subvertices should
  mirror their top-level representation, but there is no compunction for
  completeness. For example, a collection could -- and probably should
  -- contain summarised representations.)

* Edges are encoded as a JSON object of key-value pairs, where the key
  represents the link relation and the value(s) the IRI(s). All
  vertices, at either the top or sub-levels, must have at least a `self`
  relation.

* Multiple edges under a particular link relation ought to be unique.
  This isn't mandated by the specification, but should be enforced by
  any implementation.

* State is optional, but otherwise should be an array (as discussed) or
  a hash of at least one key-value pair. (An empty JSON object is not
  valid state, but in this case the state can simply be omitted
  entirely. An empty array *is* valid state, representing an empty
  collection.)

* One could argue that the top/sub-level state distinction made here is
  similar to that of HAL, which was suggested as being unbalanced.
  However, in this model, the distinction has semantic value insofar as
  it necessarily and sufficiently demarcates a collection, where the
  top-level *is* more relevant than its children.

* This model has been designed specifically as a JSON serialisation. In
  principle, there's little stopping an XML equivalent save the lack of
  motivation for doing so, as discussed.

##### Examples

Minimal:
  
```json
{
  "links": {
    "self": "/"
  }
}
```

Simple state:

```json
{
  "links": {
    "self":    "/people/foo",
    "manager": "/people/bar",
  },
  "state": {
    "name": "Joe Bloggs",
    "mail": "j.bloggs@example.com"
  }
}
```

Collection:

```json
{
  "links": {
    "self": "/people"
  },
  "state": [
    {
      "links": {
        "self": "/people/foo"
      },
      "state": {
        "name": "Joe Bloggs"
      },
    },
    {
      "links": {
        "self": "/people/bar"
      },
      "state": {
        "name": "President Business"
      }
    }
  ]
}
```

Recursive state:

```json
{
  "links": {
    "self": "/orders"
  },
  "state": [
    {
      "links": {
        "self": "/orders/1234"
      },
      "state": [
        {
          "links": {
            "self": "/products/foo"
          },
          "state": {
            "product": "Foo 3000",
            "cost":    100
          }
        },
        {
          "links": {
            "self": "/products/bar"
          },
          "state": {
            "product": "Pro Bar",
            "cost":    25
          }
        },
        {
          "links": {
            "self": "/products/quux"
          },
          "state": {
            "product": "Super Quux",
            "cost":    4999
          }
        }
      ]
    }
  ]
}
```

It's worth noting that while recursive state is supported, it is
unlikely to be regularly employed productively as it doesn't reflect
many real world use-cases. It could be useful, for example, when
representing a "stateful" collection (i.e., where a collection has
non-trivial top-level state):

```json
{
  "links": {
    "self": "/person/foo"
  },
  "state": [
    {
      "links": {
        "self": "/person/foo#self",
        "children": [
          "/person/bar",
          "/person/quux"
        ]
      },
      "state": {
        "name":     "Joe Bloggs",
        "children": ["bar", "quux"]
      }
    },
    {
      "links": {
        "self": "/person/foo#children"
      },
      "state": [
        {
          "links": {
            "self":   "/person/bar",
            "parent": "/person/foo"
          }
        },
        {
          "links": {
            "self":   "/person/quux",
            "parent": "/person/foo"
          }
        }
      ]
    }
  ]
}
```

This is admittedly messy and something of a shortcoming, insofar as this
specification is concerned. In reality, a stateful collection isn't
really a collection at all; it, like in the above example, is a genuine
entity that happens to include a one-to-many relationship. *If* it is
necessary to fully expand that relationship -- which seems unlikely --
it would be better to embed it within the top-level state:

```json
{
  "links": {
    "self": "/person/foo",
    "children": [
      "/person/bar",
      "/person/quux"
    ]
  },
  "state": {
    "name":     "Joe Bloggs",
    "children": [
      {
        "links": {
          "self":   "/person/bar",
          "parent": "/person/foo"
        }
      },
      {
        "links": {
          "self":   "/person/quux",
          "parent": "/person/foo"
        }
      }
    ]
  }
}
```

#### Protocol Semantics

As mentioned, the response from an `OPTIONS` request can do more than
supply an `Allow` header. The specification[17,18] allows for an
arbitrary response body, provided the appropriate fields associated with
a non-trivial body are present. This mechanism can be used to convey a
contractual interface for any given resource. 

The idea behind contract programming is that an interface comes with a
set of assertions that both parties (in this instance: the client and
server) must abide by during any transaction. This is enforced by
several mechanisms ("contracts"):

* *Preconditions*: Logical assertions applied against any input (either
  atomically, or holistically). This can be to a finer guarantee than
  that provided by simple type checking. For example, if providing
  postal address details, one could assert a pattern match against the
  postal code relevant to that country.

* *Postconditions*: Logical assertions applied against the output. For
  example, if computing the arithmetic mean, ensure it is between (or
  equal to) the minimum and maximum input values.

* *Invariants*: Logical assertions applied against state. For example,
  if adding an element into a queue, ensure it doesn't exceed some
  maximum length by either refusing to queue the new item, or dequeuing
  the head. (Note that this differs from pre/postconditions insofar as
  it protects against indirect manipulations.)

HTTP methods can be seen as functions against resources that map
requests to responses:

    Method[Resource] : Request -> Response

As far as clients are concerned, the preconditions -- how the request
should be constructed and transmitted -- are vital. As the client has no
control over the server's runtime, it is effectively subordinate in the
relationship: that is, postconditions and, to some extent, invariants
aren't enforceable and so can, at best, only provide information to the
client. (That said, this information may nonetheless be useful.) For
server developers, all these contracts are important for the graph's
specification. Thus the issue is how these contracts can be represented,
and to what extent.

The spectrum of allowed methods is already encoded in the `Allow`
header. Some of these don't expect (or accept) a request body: `GET`,
`HEAD`, `OPTIONS` and `DELETE`. Thus there is no need to encode this
explicitly. Moreover, the semantics (potency) of each method are well
defined, as are those of the HTTP response status codes. So we get quite
a lot for free just off the back of HTTP.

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
contract, with potential hints at indirect state change. While
postconditions are out of scope, HTTP response status codes are
sufficiently variegated that the client can at least deduce the nature
of any contract violation.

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

This is thus a reasonable mechanism to describe data schemata. However,
it has a few shortcomings; specifically the arbitrariness of type
definition extensions and intrastate interactions. To accommodate these
deficiencies, a schema representation may link, with the link relation
of `contract`, to executable code -- presumably, by not necessarily,
JavaScript -- per the Fielding constraint of "Code on Demand". This code
must represent a logical predication on the resource state, that can be
used by the client to validate input before being transmitted to the
server.

(Note that this is the reason why the vertex representation is used, so
stateful collection members can be associated with their own contract
separate from that of the collection resource.)

That is, we have a function (or a number of functions, which will be
conjoined) that takes state and returns a Boolean:

    contract : state -> Boolean

Clearly the sourcecode must be defined such that it uses a consistent
interface to expose this function to the client. How this is done is
dependent upon the language used and the mechanisms it employs (e.g.,
CommonJS modules for JavaScript). Ultimately the client is responsible
for consuming and executing this code appropriately.

**Security Advisory** Clients *should not* execute code from untrusted
sources. All trusted code ought to be run in a sandboxed environment.

For example:

```json
{
  "links": {
    "self":     "/api/example",
    "contract": "/contracts/example.js"
  },
  "state": {
    "height": {
      "label":    "Height (m)",
      "type":     "number",
      "required": true
    },
    "weight": {
      "label":    "Weight (kg)",
      "type":     "number",
      "required": true
    }
  }
}
```

...with this CommonJS contract:

```js
var inRange = function(x, min, max) {
  return x > min && x < max;
};

module.exports = function(state) {
  var bmi;

  // Reject invalid values
  if (!inRange(state.height, 0.5, 2.5) || !inRange(state.weight, 0, 200)) {
    return false;
  }

  // Calculate BMI
  bmi = state.height / (state.weight * state.weight);

  // Only allow "Normal" BMI
  // Comments on the appropriateness of BMI can be forwarded to /dev/null
  return inRange(bmi, 25, 30);
};
```

Note that the predicate augments the constraints imposed by the type
definitions. That is, type checking must be performed first, before the
executable contract, by the client.

Finally, resources may optionally support query string parameters.
These can be represented by using appropriate templating on the `self`
link of the resource. For example, presuming the following represents
the schema of a simple collection:

```json
{
  "links": {
    "self": "/people{?name,mail}"
  },
  "state": {
    "id": {
      "label":    "User ID",
      "readOnly": true
    },
    "name": {
      "label":    "Name",
      "required": true
    },
    "mail": {
      "label":    "E-Mail Address",
      "required": true
    }
  }
}
```

(It is worth noting that the HTTP specification disallows caching of
`OPTIONS` responses. This is unfortunate, but not the end of the world.)

#### Human Interface

To facilitate human interests, two link relations on a vertex have
reserved semantics: `docs` and `view`. These can point to human readable
documentation and resources that are meant for defining user interface
specifics, respectively. How these resources are represented and
interpreted by clients is out of the scope of this specification.

Despite the previous discussion, these links are to be encoded into the
representation, rather than using the `Link` response header, for the
sake of encapsulation, should it be taken out of the context of HTTP.

#### Identification and Registration

For marketing's sake, this system will be designated as **hypr**. The
media-type representing resource state and links will be known as
**hyprState** (shortened as 'hyprs', rhyming with 'Cyprus') and that
representing resource `OPTIONS` as **hyprAction** (shortened as
'hypra').

For the time being, these media-types have not been registered with the
IANA.

#### Versus Collection+JSON

One could argue that this system is very similar to Collection+JSON,
with its templating and querying functionality broken out into a
separate representation, accessed via the `OPTIONS` method. To a degree,
this is true, however there are objective improvements:

* Explicit separation of concerns, at the expense of an HTTP request,
  does a better job of encapsulating semantics and facilitates
  maintenance.

* Collection+JSON's templating mimics the semantics provided by HTML's
  `form` elements, whereas hypr builds upon this with an optional
  contractual interface that offers much finer control over type safety.

* While hyprAction representations can be complicated, it can be
  minimally simplistic and, as such, offers a progressive enhancement
  route for developers to follow.

* hypr's syntax is plainly more straightforward than Collection+JSON,
  while not skimping on expressiveness, which should encourage adoption.

That said, credit where it is due: Collection+JSON ought to be
acknowledged for paving the way towards better thought-out and justified
formats for facilitating truly RESTful APIs.

## Tooling

*TODO*

## References

1. Fielding, R. T. (2000) [Architectural Styles and the Design of
   Network-Based Software Architectures](http://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm);
   University of California, Urvine; PhD Thesis

2. Fowler, M. (2010), based on Richardson, L. (2008) [Richardson
   Maturity Model](http://martinfowler.com/articles/richardsonMaturityModel.html)

3. Nottingham, M. et al *(eds.)* (Retr. 2015) [Link
   Relations](http://www.iana.org/assignments/link-relations/link-relations.xhtml);
   IANA Registry

4. Nottingham, M. (2010) [RFC5988 - Web Linking](http://tools.ietf.org/rfc/rfc5988.txt);
   IETF RFC

5. DeRose, S. et al *(eds.)* (2001) [XML Linking Language (XLink)
   Version 1.0](http://www.w3.org/TR/xlink/); W3C Recommendation

6. Kelly, M. (2013) [HAL - Hypertext Application
   Language](http://stateless.co/hal_specification.html)

7. Wiber, K. (2014) [Siren: A Hypermedia Specification for Representing
   Entities](https://github.com/kevinswiber/siren)

8. Wilde, E. (2013) [RFC6906 - The 'profile' Link Relation
   Type](http://tools.ietf.org/rfc/rfc6906.txt); IETF RFC

9. Amundsen, M. et al (2015) [Application-Level Profile Semantics
   (ALPS)](https://tools.ietf.org/id/draft-amundsen-richardson-foster-alps.txt);
   IETF Internet-Draft

10. Sporny, M. et al (2014) [JSON-LD 1.0](http://www.w3.org/TR/json-ld/);
   W3C Recommendation

11. Lathaler, M. (2013) [Hydra: Hypermedia-Driven Web
   APIs](http://www.markus-lanthaler.com/hydra/)

12. Klabnik, S. et al *(eds.)* (2013) [JSON API](http://jsonapi.org/)

13. Amundsen, M. (2013) [Collection+JSON - Hypermedia
   Type](http://amundsen.com/media-types/collection/)

14. Crocker, D. *(ed.)* et al (2008) [RFC5234 - Augmented BNF for Syntax
   Specifications: ABNF](http://tools.ietf.org/rfc/rfc5234.txt); IETF
   RFC

15. Duerst, M. et al (2005) [RFC3987 - Internationalized Resource
   Identifiers (IRIs)](http://tools.ietf.org/rfc/rfc3987.txt); IETF RFC

16. Bray, T. *(ed.)* (2014) [RFC7159 - The JavaScript Object Notation
   (JSON) Data Interchange Format](http://tools.ietf.org/rfc/rfc7159.txt); IETF
   RFC

17. Fielding, R. et al (1999) [RFC2616 - Hypertext Transfer Protocol --
   HTTP/1.1](http://tools.ietf.org/rfc/rfc2616.txt); IETF RFC

18. Fielding, R. et al *(eds.)* (2014) [RFC7231 - Hypertext Transfer
   Protocol (HTTP/1.1): Semantics and Content](http://tools.ietf.org/rfc/rfc7231.txt);
   IETF RFC

19. Snell, J. (2014) [Internet-Draft - HTTP Link and Unlink
   Methods](http://tools.ietf.org/id/draft-snell-link-method.txt)

20. Dusseault, L. et al (2010) [RFC5789 - PATCH Method for
   HTTP](http://tools.ietf.org/rfc/rfc5789.txt); IETF RFC

21. Gregorio, J. et al (2012) [RFC6570 - URI
   Template](http://tools.ietf.org/rfc/rfc6570.txt); IETF RFC
