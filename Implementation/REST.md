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
its own, or in conjunction with the former -- is to use the HTTP 'Link'
response header to associate the resource (e.g., in plain JSON) with
another (or several others) that describes its schema. This approach
comes with the potential for very fine fidelity, but at the cost of
maintenance and, presuming links are to be dereferenced, extraneous HTTP
requests (or caching).

We can use the experiences of these attempts to prioritise constraints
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

* HTTP requests should be kept to a minimum (i.e., dereferencing URLs on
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
   developer to either generate or parse this consistently.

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
request a resource may accept (much like HTML's `form` element).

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
resulting circumlocution of data and schema complicates what is a fairly
straightforward concept.

(JSON API[12] is very similar to JSON-LD, with Hydra, but seems more
restrictive an opinionated in its design.)

### Discussion

One option would be to draw a line in the sand and just pick a
hypermedia type that fulfils as many design requirements as possible,
accepting any deficiencies as a compromise. This is certainly the most
pragmatic approach, in an engineering sense -- plus, preferably, we want
to avoid media-type proliferation -- but in this author's opinion, the
proposed solutions (mentioned above, or otherwise) are lacking. That
said, the ideas they suggest are certainly worthwhile and can be built
upon; particularly, those of HAL and JSON-LD.

Let us take stock of the mechanisms we have available to us, the design
constraints that have been imposed and the system we are trying to
model.

#### State

The ultimate aim of a hypermedia type is to model a connected graph of
information. Each vertex in the graph contains state, which much be
encapsulated, and has edges to other vertices (links). Without loss of
generality, the edges can be thought of as directed; if there's a
bidirectional relationship between any two vertices, the edge can simply
be expressed in each of them. Cycles are certainly permitted in the
graph; including loops (links to self), which are useful when resources
are taken outside the context of HTTP (e.g., stored on disk).

Vertices are uniquely addressable (i.e., referenced) by URL and are the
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
which takes this, amongst other things, to the extreme) encode both
protocol semantics *and* some form of templating structure for the
respective HTTP request body (if any). Similarly, other solutions are
often criticised for not explicitly encoding any protocol semantics.

Thus the question is: How much metadata should a vertex's resource
expose for valid edges' protocol semantics? Given HTTP provides a
mechanism to encode valid request methods on a resource via the
`OPTIONS` method, which should return an `Allow` response header field
and *can* include an arbitrary response body, it seems highly
appropriate to use this to encode protocol semantics per vertex.

Indeed, the `OPTIONS` response body can be thought of as contractual
interface for any particular vertex. Thus, we not only get a clean
separation of concerns, but also a degree of type safety on how vertices
are interacted with. All for the cost of just one extra HTTP request!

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
  type of `people`, so the client knows we're dealing with HR data.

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

* The `PUT` request is constructed and submitted to `/people/foo`. The
  client waits for a 2xx status code (e.g., `204 No Content`), or
  otherwise, which is reported back to the user.

The point is, of course, that link relations are key to encoding
application semantics. *How* they are interpreted is outside the scope
of the API itself. (As link relations can be URLs, one could imagine a
link relation repository, that could act as a client ontology per the
above.)

It should also be noted that, presumably, a RESTful API exposes an
underlying data model from some service and/or persistence layer. A
priori, this can impose a tight coupling with consequential engineering
restraints. Thus careful thought ought to be put into any API's design.

#### Presentation and Documentation

Of course, while self-describing data -- as far as machines are
concerned -- is our aim, some [many] APIs still ought to be consumable
by human agents. This is where the `Link` HTTP response header field can
be used with more efficacy.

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
the sake of homogeneity, all state will be encoded as part of a
collection. This opens a question, hinted at earlier: Should state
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

We can thus encode this into ABNF[14], where repetitions are
conventionally interposed by commas:

    vertex = "{"
               *1(DQUOTE "links" DQUOTE ":" links ",")
               DQUOTE "state" DQUOTE ":" ( state / "[" 1*(vertex) "]")
             "}"

    links  = "{" 1*(relation ":" url) "}"

    state  = JSON

Details are omitted for the sake of brevity and understanding. However,
we note the following:

* By allowing the alternation between state and an array of subvertices,
  we actually negate the need for a "collection of one". (Note there is
  no compunction for subvertices to match their top-level
  representation.)

* Edges are encoded as a JSON object of key-value pairs, where the key
  represents the link relation and the value the URL.

* The above grammar specifies the hash of links to be optional at all
  levels. However, in practice, the vertex-level links *must* be present
  and *must* have a `self` relation. State-level links are optional and
  don't require a `self` relation, but this is advisable.

* State can be arbitrary JSON, but in practice will probably be a hash
  of key-value pairs.

For the time being, this media type has not been given an
identification, nor been registered with the IANA.

##### Examples

Minimal:
  
    {
      "links": {
        "self": "/"
      },
      "state": null
    }

Simple state:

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

Collection:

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

Recursive state:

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

#### Protocol Semantics

...OPTIONS

#### Human Interface

http links to docs and view hints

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

14. Crocker, D. *(ed)* et al (2008) [RFC5234 - Augmented BNF for Syntax
   Specifications: ABNF](http://tools.ietf.org/rfc/rfc5234.txt); IETF
   RFC
