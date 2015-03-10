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
is thus not one borne from a lack of understanding. It is the practical
problems associated with tooling and, importantly, mechanisms for
encoding the graph in the first place.

## Hypermedia Type

JSON is popular because it is simple, very lightweight and can be easily
consumed by JavaScript, which the majority of web API client logic is
ultimately implemented in. However, JSON is ostensibly not a hypermedia
format and, as such, a lot of the technical discussion around HATEOAS
derives from this impedance mismatch.

The standard resolution is to "hack" special hypermedia properties into
JSON documents, but many solutions are either lacking or overly
complicated. A less common, but increasingly popular solution -- used on
its own, or in conjunction with the former -- is to use the HTTP link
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

Specifically, each resource (state) comes with a set of links -- apropos
of nothing -- indexed by their relation, and optional embedded state
(following the same pattern). This affords an arbitrarily nested
structure of state with associated links.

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

#### JSON-LD and Hydra

JSON-LD[9] can be seen as a type annotation system on top of standard
JSON. This has the benefit that JSON-LD data can simply be inserted into
existing APIs that serve plain JSON to augment it with both application
semantics and linking, under a particular context.

The standard notion of link relations is somewhat indirect, by virtue of
JSON-LD's identifier annotation implying the relation. Nonetheless, this
is present. Moreover, Hydra[10] can be used in conjunction with JSON-LD
to define additional vocabulary to facilitate protocol semantics and
request templates.

The strength of JSON-LD, with Hydra, is also its weakness: Allowing the
contextualisation to be shimmed into existing data makes for easy
adoption, while maintaining separation of concerns; however, the
resulting circumlocution of data and schema complicates what is a fairly
straightforward concept.

#### JSON API

[11]

### Chosen Solution XXX

Draw a line in the sand without media-type proliferation

OPTIONS

Links apropos of nothing (i.e., just of resource, rather than specific
property)

? expose link: can make any request (i.e., using OPTIONS), or only those
allowed by exposing resource. For an API, go with the former

## Tooling

*TODO*

## References

1. Fielding, R. T. (2000) [Architectural Styles and the Design of
   Network-Based Software Architectures](http://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm);
   University of California, Urvine; PhD Thesis

2. Fowler, M. (2010), based on Richardson, L. (2008) [Richardson
   Maturity Model](http://martinfowler.com/articles/richardsonMaturityModel.html)

3. Nottingham, M. et al *[eds.]* (Retr. 2015) [Link
   Relations](http://www.iana.org/assignments/link-relations/link-relations.xhtml);
   IANA Registry

4. Nottingham, M. (2010) [RFC5988: Web Linking](http://tools.ietf.org/rfc/rfc5988.txt);
   IETF RFC

5. DeRose, S. et al *[eds.]* (2001) [XML Linking Language (XLink)
   Version 1.0](http://www.w3.org/TR/xlink/); W3C Recommendation

6. Kelly, M. (2013) [HAL - Hypertext Application
   Language](http://stateless.co/hal_specification.html)

7. Wiber, K. (2014) [Siren: A Hypermedia Specification for Representing
   Entities](https://github.com/kevinswiber/siren)

8. Wilde, E. (2013) [RFC6906: The 'profile' Link Relation
   Type](http://tools.ietf.org/rfc/rfc6906.txt); IETF RFC

9. Sporny, M. et al (2014) [JSON-LD 1.0](http://www.w3.org/TR/json-ld/);
   W3C Recommendation

10. Lathaler, M. (2013) [Hydra: Hypermedia-Driven Web
   APIs](http://www.markus-lanthaler.com/hydra/)

11. Klabnik, S. et al *[eds.]* (Retr. 2015) [JSON API](http://jsonapi.org/)
