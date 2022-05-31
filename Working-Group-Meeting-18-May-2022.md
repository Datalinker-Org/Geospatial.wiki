# Working Group Meeting 18 May 2022
* In attendance: Andrew Cooke, Gordon Morris, Jason Hale, Megan Wyllie, Roger Wanless, Willis Ritchie
* Apologies: Scott W, Andrew O, Neil G

## Agenda

## 1.   Communicating data set quality ([#27](https://github.com/Datalinker-Org/Geospatial/issues/27))
Last time we spent most of the time discussing this issue.  There are some notes in the wiki and some notes in the issue about our discussion. Two key outcomes noted down from a specification perspective:
* Great desire to use a number of elements from ANZ Geospatial Metadata Standard.  It is a profile (a set of required fields) out of ISO19115-2, the Geospatial Metadata Standard and ISO19115-3 the raster data. This is covered in item 2 below.
* Desire to understand if data has been modified from its official form - some sort of checksum. This is covered in item 3 below.

## 2.   Integrate ISO19115 spatial metadata ([#36](https://github.com/Datalinker-Org/Geospatial/issues/36))
Issue added.  From a search found a data interoperability working group in Alaska that created a JSON schema for the entire ISO19115 Geospatial Metadata Standard spec and published it as an open source specification. This has been published under the Library GPL licence.  We have forked the library so it can be updated to the latest JSON Schema version. A pull request ([#38](https://github.com/Datalinker-Org/Geospatial/pull/38)) linking to it has been done.
This gets us halfway to solving the problem.  Andrew thinks there is still a discussion to be had about which of the hundred fields in the ISO19115 metadata people most commonly want to use.  The conversation last time was about lineage, abstract and the geospatial resolution fields.
Andrew commented that he is looking for some good diagrams to go with it.

**Action: The group was asked to go into issue #36 and comment on what fields you think should be using out of the ANZ or ISO standards.**

## 3.  Add support for signing or checksums of elements to confirm validity  ([#37](https://github.com/Datalinker-Org/Geospatial/issues/37))
This issue is concerned with the question that we want to know where this data came from and when was it created or modified. This is relevant to records on-farm like fertiliser applications. Did someone modify it but not update the metadata? There are a few proposed simple standards for digital signatures and one is proposed in this issue.  Andrew wonders what problem are we solving and does it really exist at the moment or can we put it off.

**Action: The group was asked to go into this issue and provide some feedback.**

## 4. Activities on Geospatial features  ([#39](https://github.com/Datalinker-Org/Geospatial/issues/39))
This is about how you would represent activities that occur on spatial features.  For example, spraying, applying fertiliser, cutting hay.  They may not be just machine activities but could be observations as well.  There is an observations and metrics service that the Open Geospatial Consortium provides but there are hundreds of fields and a complex model.  Andrew suggested we look at ADAPT and the ADAPT Common Object Model.  It includes things like farms, growers, crop zones, fields, field boundaries, logged notes, equipment, person, prescriptions, guidance patterns, implements, products, work items, work orders, summaries.

ADAPT is partly finished.  Most of the work was done in 2015, with more in 2020. People are still working on it but the documentation has not been updated to the same extent. ADAPT has all the right data structures.  Each of the things in ADAPT has the ability to link to a geospatial representation like a list of plots or crop zones or specific rows.  ADAPT is more like a database model with a collection of tables and the tables have ids in them rather than a full object model.  It is harder to represent their model as JSON.

The reason Andrew has suggested this may be a useful model to inform our work is because it is widely recognised and because it is being used for planting, spreading, spraying and harvesting.  The downside is that it doesn't nicely fit a JSON resource model.

Andrew shared a diagram of a potential object model based on the entities from ADAPT but using the spatial features and based on ObservationType.  This includes:

* a work order resource that contains a list of work items
* a work item resource that defines activities carried out in a single pass of the feature
* a work item operation type defining details of a single operation within a work item
* a machine resource
* an implement resource
* an operation product type
* a product reference type.

**Action: Andrew will load the diagram into an issue  ([now #41](https://github.com/Datalinker-Org/Geospatial/issues/41)).  The group should review and provide comments.**

We decided that if you have examples of where you have transmitted or shared fert plans, fert records, spray plans or records, or other field activity data, you could share these (confidentially) with the Rezare team and we can review to see how the structure would fit and if there are other necessary fields.

**The next meeting is due on 1st June.  Andrew may change the date because he will be in Canada then.**