# Design

## Overview

We intend to develop a web application to expose a variety of HGI
processes to end users for self service. The entire application stack
needs to be designed and built against the following requirements:

* Separation of concerns
* HTTP and REST best-practices
* Multiple, pluggable backend services

### Separation of Concerns

All aspects of the system should be highly modular and, potentially,
swappable with compatible components. This has the obvious potential for
better maintainability and testability.

### HTTP and REST

Communications should respect the HTTP protocol and follow the RESTful
model. In particular, the use of hypermedia to create a navigable API
(i.e., HATEOAS) with machine-readable application semantics. That is, a
suitable client can access the API and understand what the data
represents, so it can render a meaningful representation for the end
user.

### Distributed Services

The processes that need to be exposed cannot be fully known ahead of
time, as such the system needs to allow additional services to be
registerable and "just work", as though -- as far as the end user is
concerned -- they were completely integrated into the system.

## Frontend Client

The frontend will be a browser-based client to the HGI process APIs,
which are provided by the backend. It can be thought of as an API
browser -- not dissimilar to how Firefox, or whatever, is an HTTP
browser -- although it will be set to a fixed backend (like a web
browser that can only access one domain).

The frontend will be served by a frontend server, completely orthogonal
to the backend. While it will have the appearance of a single-page
application, the URL will be used statefully and correspond to the
backend end-point. For example:

    abc123 backend:
    http://abc123.backend/foo/bar

    Frontend URL:
    http://frontend/abc123/foo/bar

An isomorphic approach should at least be tried...

### Security

Authentication and authorisation are ultimately the backend's problem,
but the data must be delegated to the backend from the frontend.

The frontend will sit behind a Shibboleth gateway. Upon authentication,
a token can be created that serialises appropriate user information
(e.g., username, etc.), to be passed around for subsequent processes to
consume.

A token can be passed using HTTP authentication, using the "Bearer"
keyword. Tokens should be decomposable into a basic authentication
username and password pair, for backwards compatibility.

## Backend

[Write something here.]
