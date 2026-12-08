# AAuth Rich Resource Requests (R3) 1.0

This repository contains the AAuth Rich Resource Requests (R3) 1.0 draft specification.

## Overview

This specification extends the AAuth Protocol with structured, vocabulary-based authorization. Resources publish content-addressed R3 documents and advertise vocabularies describing their operations, such as MCP, OpenAPI, gRPC, and GraphQL. Agents request access in those vocabularies, and auth tokens carry the granted operations in the same format.

## Status

This document is being worked on by the OpenID Foundation AAuth Working Group. It was contributed as [draft-hardt-aauth-r3-00](https://datatracker.ietf.org/doc/draft-hardt-aauth-r3/00/).

The latest published draft is at [https://openid.net/specs/aauth-r3-1_0.html](https://openid.net/specs/aauth-r3-1_0.html).

## Builds

You can view the latest editors' draft at [https://openid.github.io/aauth-r3/main.html](https://openid.github.io/aauth-r3/main.html).

Previews for each branch of this project are automatically built and published at the URL https://openid.github.io/aauth-r3/$branchname.html.
Previews for branches associated with pending Pull Requests are accessible using this pattern.

To build locally, install [mmark](https://github.com/mmarkdown/mmark) and [xml2rfc](https://pypi.org/project/xml2rfc/), then run `make`.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) to learn how to contribute to this project.

The working group is agent native. See [AI Assistance](CONTRIBUTING.md#ai-assistance) for how AI tools and agents may be used in meetings, on the mailing list, and on GitHub.

## Contact

For further information and to get involved, please visit the [OpenID Foundation AAuth Working Group website](https://openid.net/wg/aauth/) and the [working group repository](https://github.com/openid/aauth).
