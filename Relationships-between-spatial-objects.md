These specifications recognise that there are many different types of spatial data in agriculture. Some entities are related spatially, while others are related in other ways. Our specifications define a number of different entities that may be spatially linked, but not "contained".

## Spatial Relationships

For instance, a local council rating unit (often called a "property") may "contain" or "be built up from" individual land titles.
However, an operating farm unit (a "holding") may spatially overlay a "property", but may also lease land from adjoining properties, or exclude land leased to a neighbour. It may also overlay reserve land or paper roads that are not part of the "property".

A holding may comprise several land management units ("sites") but they might not cover the full extent of the "holding". For instance, a lake or stream might be excluded.

Cultivated land, permanent crops, and managed livestock areas ("plots", which represent paddocks, crops, and horticultural crops) likely fit within the land management "sites" and therefore a holding. However, plots may not cover the full spatial extent of sites and holding. There may be land that is not actively farmed, including buildings, forests, and other land uses.

The figure below shows how spatial features may occupy similar spatial area while not being completely related.
![Illustration of spatial layers](https://github.com/Datalinker-Org/Geospatial/blob/master/wiki-content/SpatialDataExplanation.png)
_Thanks to Sam Ragnarsson for the base diagram._

Each spatial entity derived from the base **ResourceType** class has a set of _Links_, which can be used to link to other related objects.

## Non-spatial Relationships
Spatial entities may also have relationships with non-spatial entities. For instance, an operating farm (holding) may be associated with the business that runs that farm (an Organization) or even the principle contact person (a Person) or official contact point (ContactPoint).

Our specification does not define these entities, but instead relies on the entity definitions provided by [schema.org](https://schema.org). Schema.org defines data models for many common entities, such as [Organization](https://schema.org/Organization), [Person](https://schema.org/Person), and [ContactPoint](https://schema.org/ContactPoint).

At the time of writing, schema.org does not provide a JSON-Schema version of its entities, but [charlestati](https://github.com/charlestati/schema-org-json-schemas) has created a generator and a set of schemas that you can use. There is a [Datalinker-Org fork of this repository](https://github.com/Datalinker-Org/schema-org-json-schemas) that you can use.