## Introduction
This repository defines specifications that support standardised geospatial data for agriculture. The specifications in this repository seek to build on existing work, including spatial data projects carried out by AgGateway, INSPIRE, and Open Ag Data Alliance.
The initial work on this project was funded through the New Zealand Agritech Industry Transformation partnership and carried out with the input of a number of New Zealand and Australian geospatial and agriculture specialists.

## Getting involved with this project
This is an open-source project published under the [Apache 2.0 Licence](https://github.com/Datalinker-Org/Geospatial/blob/master/LICENSE). The copyright holder on behalf of industry is the NZ Tech Alliance, of which Agritech New Zealand is a member.
* If you see something that needs fixing, have a suggestion or a question, please [submit an Issue](https://github.com/Datalinker-Org/Geospatial/issues). We advise that you do a quick search to see if a similar issue has already been submitted, and you are welcome to comment on existing issues providing your comment stays on topic and adds useful information.
* You are welcome to suggest changes and improvements. Please create a [fork](https://github.com/Datalinker-Org/Geospatial/fork), make your changes to that fork, and then submit a [Pull Request](https://github.com/Datalinker-Org/Geospatial/pulls) with your changes. For more information about how to do this, see the [GitHub Docs](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request).
* From time to time, we run facilitated workshops and discussion groups. You are welcome to contact the repository owner to find out about these. The brief meeting notes from discussions [can be found here](https://github.com/Datalinker-Org/Geospatial/wiki/Meeting-notes).

## Using these specifications
There are several ways that you can use these specifications to share agricultural data:
* Use the [JSON Resources](https://github.com/Datalinker-Org/Geospatial/tree/master/resources) in your applications. You might use these to pass data through a range of APIs and protocols, including non-HTTP protocols.
* Implement JSON REST APIs that deal with the JSON Resources as non-spatial attributes. We provide some [OpenAPI URL schemes](https://github.com/Datalinker-Org/Geospatial/tree/master/url-schemes) that you might use to generate your implementations, or to create clients that access other people’s implementations.
* Implement or use GeoJSON APIs that embed the JSON Resources as properties within [RFC-7946 GeoJSON](https://datatracker.ietf.org/doc/html/rfc7946) features. This approach will also be compliant with [Open Geospatial Consortium OGC API Core (Features)](https://github.com/opengeospatial/ogcapi-features).

These specifications use OpenAPI v3.1.  The JSON schema version used is 2020-12. 

## Understand the specifications
There are some useful pages to help you understand the specifications:
* [[Relationships between spatial objects | Relationships-between-spatial-objects ]]
* [[Resources and other data types | Resources-and-types ]]
* [[Embedding resources into GeoJSON features]]
* [[Identifier schemes and Well-known identifiers]]

