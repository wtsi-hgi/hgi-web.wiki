# On RESTfulness

1. [Hypermedia](Hypermedia)
2. Modelling the Graph
3. [hypr: A Hypermedia Type](hypr)
4. [Procedural-Graph Interface](PGI)

# Modelling the Graph

It is important to thoroughly establish the underlying model which needs
to be represented.

Broadly, we have an information system on a connected graph. Each vertex
holds arbitrary state, which can be manipulated in particular ways, per
the semantics of HTTP[1,2], which is used as the communications medium.

## HTTP Semantics

The spectrum of operations one would want to perform on an information
system are well represented by HTTP methods, the semantics (potency) of
which are well defined. Of the eight methods delineated in its
specification, four are particularly relevant:

Method             | Nullipotent | Idempotent | Description
------------------ | :---------: | :--------: | ------------------------
`GET` (and `HEAD`) | &#10003;    | n/a        | Retrieve the resource (or just the headers thereof)
`PUT`              | &#10007;    | &#10003;   | Create or update the resource
`POST`             | &#10007;    | &#10007;   | Create a subordinate resource
`DELETE`           | &#10007;    | &#10003;   | Delete the resource

n.b., `POST` is defined per [1], rather than with its updated,
overloaded form from [2].

In addition to these, the `PATCH`[3], `LINK` and `UNLINK`[4] extensions
*may* also prove useful. `PATCH` particularly would facilitate updates
by diff, reducing network usage against resources with larger states. It
is unclear how useful `LINK` and `UNLINK` would be in the context of a
client outside of schema definition.

Moreover, the semantics of HTTP response status codes are, again, both
well defined and sufficiently variegated to provide useful feedback on
the outcome of any transaction.

### A Note on `OPTIONS`

An `OPTIONS` request on a resource is, if supported, meant to return a
response that includes an `Allow` header, listing the supported HTTP
methods of that resource. The HTTP specification also affords the
possibility of a non-trivial entity body.

It is sometimes discussed that this body could be used to provide
additional information that is relevant to the resource's options (e.g.,
resource schema, such that `POST` requests can be correctly formed).
Indeed, this appears to be the perfect channel to represent such
information.

However, there is a problem.

The HTTP specification expressly forbids caching of `OPTIONS` responses.
This is a deal breaker as it implies that, using the method in the way
described here, would incur at least two HTTP requests for every
resource. Pipelining *may* mitigate that, providing it's supported, but
shouldn't be relied upon. Moreover, there is real potential for the
`OPTIONS` body to be simply stripped out by any interposing proxy
servers.

While a frustrating state of affairs, the lack of caching is justified:

* The values of the `Allow` header on a resource could easily change
  without warning.

* Including a body in the `OPTIONS` response muddies the water with
  respect to the representation of a resource: It is seen as a "side
  channel", against a resource's true representation, which should not
  be supported.

Indeed, the implication from the HTTP working group is that `OPTIONS`
only persists for backwards compatibility. The `Allow` header still has
currency, but can be included from any type of request.

### ACID

HTTP is a stateless protocol, thus requests on resources are
transactional in nature. An important assurance that transactional
information systems can guarantee is ACID: Atomicity, Consistency,
Isolation and Durability.

* *Atomicity* ensures only successfully completed transactions are
  committed. Unlike some traditional DBMSes, HTTP request-response
  cycles cannot be grouped into a larger commit at the protocol level
  and so are already atomic in that sense. It would be the server's job
  to ensure true atomicity.

* *Consistency* ensures state transitions are valid. This is not
  expressible at the protocol level, but scope exists for such
  assertions to be available on the server to process and enforce.

* *Isolation* ensures concurrent transactions are equivalent if they
  were serialised. Presuming the server only has one NIC and runs as one
  process, HTTP requests will necessarily be serialised. However (and
  otherwise), additional safety can be guaranteed by enforcing a locking
  mechanism to force serialisation by validating state (e.g., comparing
  ETags with the `If-Match` request header).

* *Durability* ensures committed transactions are resilient to failure.
  Again, there is no protocol level support but rather something that
  should be assured by the server. Typically, this will be an HTTP
  wrapper over some other information store and will simply inherit
  durability from that.

Clearly providing an ACID guarantee is within the remit of the model,
albeit delegated largely to the server rather than at a protocol level.
That said, HTTP's semantics do provide significant assistance in
achieving this aim.

## The Graph

Each vertex can be independently referenced via its IRI[4] over HTTP.
While IRIs don't necessarily impose a structure (e.g., `graph:f00ba4` is
a valid IRI), when used over HTTP there is the implication of a tree.
This impedance mismatch with a connected graph needs to be resolved.

A tree structure suggests a relationship between a node and its
children, which is exemplified in current usage. Indeed, the *original*
HTTP specification imposes this subordinate relationship. While this has
been subsequently relaxed, in the context of a web API it provides the
useful cognitive model of items and collections.

Collections should be homogeneous, in that all entities are of the same
class (respective to their parent). When a resource has multiple
collections, potentially of different types, then without loss of
generality this can be represented as a collection of collections. For
example:

       Buildings         Collection of collections of collections
          /|\
         / ...
       Apartment         Collection of collections
       /       \
    Rooms     People     Collections
     /|\       /|\
    . . .     . . .

This example also serves to illustrate the structural problem with
mapping a graph on to a tree: It would be reasonable for an information
system to normalise the `People` node as a sibling of `Buildings`, but
then each building's `People` collection would duplicate data. Thus, a
"dummy vertex" would be needed that provides a mechanism to link back to
a collection elsewhere in the tree (e.g., either encoded in the
representation, or using HTTP redirection; cf., POSIX symlinks and hard
links, respectively):

       Buildings        People
          /|\            /|\
         / ...          . o .
       Apartment          :
       /       \          :
    Rooms     People      :
     /|\       /|\        :
    . . .     . x .       :
                :         :
                 " " " " "

This machinery restores the graphical nature of the structure.
  
Unlike vertices, there is no mechanism to store edge data independently.
Thus, they must be encapsulated within each vertex's representation.
Without loss of generality, the edges can be thought of as directed; if
there's a bidirectional relationship between any two vertices, the edge
can simply be expressed in each of them. Cycles are certainly permitted
in the graph; including loops (links to self), which are useful when
resources are taken outside the context of HTTP (e.g., stored on disk)
and as a means for symbolic linking. What's important to infer is that
the relationship an edge represents between two vertices must be encoded
with its means of reference.

### State, Integrity and Manipulation

Each vertex can contain arbitrary state data. Whether this is static or
dynamically generated is irrelevant. If a vertex is the parent of a
collection, then that collection -- in terms of its metadata -- is
considered to be part of said vertex's state. A vertex's edges are not
considered to be part of its state, however it may be true that edges
are derived from state (and vice versa). As such, stateless vertices are
effectively redundant, so needn't be representable. (If a use case for a
truly stateless vertex arises, it can always be represented with vacuous
state.)

The arbitrariness of the state data affords it no transparency when it
comes to semantics. As such, all data meant for consumption and
manipulation should be typed in some meaningful way without allowing the
spectrum of which to spiral out of control:

* Primitive Scalar Types
  * Bottom
  * Textual
  * Numeric
  * Temporal
  * Logical (i.e., Boolean)
  * Enumeration (n.b., Boolean is a special case)
  * Binary

* Homogeneous Vector Types
  * Simplex (i.e., collection of scalars)
  * Complex (i.e., collection of state)

Additional metadata can augment type definitions (e.g., such as
mutability, default values, optionality, etc.) to provide a rich type
checking system and maintain the integrity of each vertex's state.
Indeed, this is the beginnings of a contractual interface.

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

As the client has no control over the server's runtime, it is
effectively subordinate in the relationship. As such, the postconditions
(and, to some extent, invariants) aren't enforceable, but may still
provide useful information. While it is important that the server always
checks the preconditions, it would also be possible for this to be done
on the client before a request is even submitted.

In the context of HTTP and the RESTful architecture, the Fielding
constraint of "Code on Demand"[5] could be used to enhance simple type
checking into a fully fledged programmatic preconditions contract. (As
the invariants contract involves indirect state changes, which would be
actioned by the server, there is no way that this can be enforced by the
client. However, it can be hinted at via mutability.) It follows that

## References

1. Fielding, R. et al (1999)
   [Hypertext Transfer Protocol -- HTTP/1.1](http://tools.ietf.org/rfc/rfc2616.txt);
   IETF RFC2616

2. Fielding, R. et al *(eds.)* (2014)
   [Hypertext Transfer Protocol (HTTP/1.1): Semantics and Content](http://tools.ietf.org/rfc/rfc7231.txt);
   IETF RFC7231

3. Dusseault, L. et al (2010)
   [PATCH Method for HTTP](http://tools.ietf.org/rfc/rfc5789.txt);
   IETF RFC5789

4. Snell, J. (2014)
   [HTTP Link and Unlink Methods](http://tools.ietf.org/id/draft-snell-link-method.txt);
   IETF Internet-Draft
