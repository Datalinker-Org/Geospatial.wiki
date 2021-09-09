One of the hardest things about interchanging data between different systems can be making sense of the identifiers used by the other parties, and aligning them with the identifiers used within your own business.

These Geospatial specifications address this by ensuring that every resource (based on `ResourceType`) has the following properties:
* `id` - a string field that should be a UUID (universally unique identifier) in new implementations, and is issued by the source system or the server. This is primarily used with fields in the `MetaDataType` to support organisations to develop synchronisation.
* `@self` - a URI or URL that points to the resource itself so that a client application can GET (or even PUT to update if allowed) the resource without having to figure out how specific URLs and queries should be constructed in the server's API. This means clients can be built independently of the servers.
* `identifiers[]` an array of the (potentially single or multiple) identifiers associated with the resource.

## How identifier schemes work
We have used the same method for handling identifiers of different sorts as that used by the International Committee for Animal Recording ([ICAR Animal Data Exchange](https://github.com/adewg/ICAR)). The each member of the idenfifiers array is an `IdentifierType`, which has two properties:
* `scheme` - a URI based scheme that uniquely defines the type of identifier. This could be any URI, but by convention it is a reversed domain similar to that used in some app stores. See the examples below.
* `id` - a string that contains the identifier of the resource within that scheme.

For instance, some New Zealand examples of holding (farm, orchard, or vineyard) identifier schemes include:
| Scheme | Description | Example id |
| --- | --- | --- |
| gs1.standards.gln | GS1 Global Location Number | 8712345678906 |
| nz.govt.farmsonline | NZ Government FarmsOnline ID | WK-3284-0917 |
| nz.nait.pica-location | NZ NAIT PICA associated with a farm | 12345678 |
| nz.agribase | AgriBase ID for a farm | TA001119 |

## Well-known identifier schemes
Files in the [\well-known](https://github.com/Datalinker-Org/Geospatial/tree/master/well-known) folder of the repository can be used to maintain the list of common identifiers for resources. 
* `schemes-HoldingResource.json` - schemes for Holdings (Farms, etc)
* `schemes-SireResource.json` - schemes for Sites (Land Management Units, blocks)
* `schemes-PlotResource.json` - schemes for Plots (paddocks, subblocks, fields)
