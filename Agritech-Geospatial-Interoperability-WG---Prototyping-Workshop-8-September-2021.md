## Welcome
The participants were welcolmed to the meeting.  The new contact person for the group was introduced.

## Project Overview
We were given some background on the project, particularly for the participants who had not been involved before.  He spoke about Agritech NZ’s involvement and the funding from MPI.

The specifications of the MVP in the GitHub repository were reviewed and it was mentioned how the participants may use them.  The specifications have been developed under an open Apache-2.0 licence which means anyone can contribute to it and anyone can use it.  If any of the participants want some help and say that some work is confidential, then we will respect that confidentiality and not use the information in any other way.

We had a refresher on the GitHub repository and it was suggested if you are new to the group that you start with the [Wiki](https://github.com/Datalinker-Org/Geospatial/wiki/Relationships-between-spatial-objects).  We were reminded that we have defined a “Minimum Viable Product” specification.  In particular we have defined holdings, sites and plots in Json schema specifications.  There is an [entity diagram](https://github.com/Datalinker-Org/Geospatial/wiki/Resources-and-types) in the wiki. The URL schemes were discussed in more detail and reference made to the Array and the GeoJSON example specifications.  The latter was recommended as one of your example building blocks for building APIs.  There are tools that can be used to generate code from OpenAPI software specifications.  One good example is [AutoRest](https://github.com/Azure/AutoRest) developed by Microsoft on Azure (see the [blog](https://devblogs.microsoft.com/azure-sdk/code-generation-with-autorest/)) and another if you are not a Microsoft developer is [OpenAPI Generator](https://openapi-generator.tech/).  Using the tools will shorten down the lifecycle for implementing this stuff.

## Support in Prototyping Phase
As you move into this next prototyping phase, Rezare will provide you support.  There are opportunities through the working group to work with other parties on your prototyping.  

If you want help or wish to ask questions, send Don Wilson an email.  

Post issues on the Issues tab in GitHub if you want to make suggestions about the specification or raise issues that may be relevant to others in the group. This gives the chance for everyone to have a say.  

If you are feeling confident about making suggestions, branch the code repository, make a suggestion and do a pull request.  Pull requests will be reviewed by people and we will have an issue so it can be discussed by as many people as possible.

Some things like biosecurity and biodiversity that don’t fall into a normal paddock use case will be in a separate piece of work that we will talk about later.
If you have developed an API and want to try it with other people or if you are developing a client and want an API to point to, mail Don and we will put you in touch with some others.  Let us know what you are planning to work on and the sort of people you would like to work with.

In terms of support between now and the end of November we will:

* Help you with technical questions
* Help your developers with their technical questions
* Facilitate discussion around potential changes to the specification or fixes to things that are broken
* Put you in touch with other people doing relevant things.

After November you can still post an issue and this community will do their best to support this.  That is the point of making this an Open-Source project.  

## Sharing of current or proposed activity by group members
Participants gave a brief summary of what they hope to work on. 

*This has been anonymised because the minutes may be viewed by the public.*
* Years ago built a national biodiversity management system for conservation groups.  Keen to do another one integrating a QEII block on a farm (pests, planting, running a nursery, fencing) with commercial  or Open-Source farm management systems (hence the Open API).
* A participant from the wine industry in South Australia – will share block level data with spatial data providers to return imagery, then will create spatial work orders and share it for use on tractors.  Plan to do this by end of November.
[There are a number in the group involved with vineyards and there could be some good interactions as a result.]
* Involved with Health & Safety and making sure people are safe on site.  Have farm boundary at present and are looking at making the block level visible for visitors so they know the name of the block, where it is and can navigate around the site.  Want a very simple way of importing blocks from other systems so that farmers don’t have to redraw them.  Then create simple visualisations of the blocks using colour schemes.
* Looking for people who want to use the technology in terms of sharing GeoJSON files in a trustworthy way. You can arrange to test their PoC.  Looking at 2 specific use cases – 
   1. paddock provided for a farm environment plan to share with key stakeholders like a council or a farm auditor or consultant; 
   2. around the N cap policy when fertiliser is applied to a paddock – share with a council and prove that it is applied only there and not somewhere else. 
* Working on a small spray plan tool for horticulture.  Hoping to bring this in for the mapping aspects of this tool, probably not until next year.
* Have a requirement for developing a form for fertiliser submission.  Want third parties to be able to submit fertiliser applications via API.  The key thing is to identify the farm and provide fertiliser details and when it has been spread over the farm.  Need to have something in place until there is a national solution.
* Mostly working in the kiwifruit industry, sharing data across the kiwifruit value supply chain from the beginning to the end.  Will be useful to look at reference data like where the blocks are and have other layers with some of the activities.
* Have an integration platform as a service called PureFarming which is the plumbing to connect different applications.  Will support bulk interchange of bulk farm, block and paddock outline data.

*Contact Don if you wish follow up any of these activities.*

## Next Phase of Work in the Geospatial area
There seemed quite a bit of desire from previous meetings to keep working together on this stuff and to move on to some of those things we think could be valuable.  This might include:
* Non-paddock or non-productive areas particularly biodiversity and forestry areas
* Interchange hazard information such as with other services like the ambulance service
* Activities or observations - work orders like request to spray an area; documentation that an area has been fertilised or sampled.
* Points of interest – categorisation and attributes.

This would build on the MVP to include these additional things.

Still trying to organise this and don’t know the timing yet but trying to get it underway as soon as possible.  The process we follow will be very similar to the way it was done so far to come up with some specifications.

## Use Cases
A template was suggested for defining use cases, for sharing later, the pros and cons.
* Problem statement
* Description
* Potential outcomes
* Success criteria.

Please post use cases in GitHub on the Issues tab.  They don’t have to be issues but maybe documentation like this.  Use parts or all of the template to document your use case.

You may describe what you are doing or you may say what you are trying to do but have some questions about it.

## Relationship between entities
It was noted that some entities have relationships (for instances, potentially linkages between holdings and plots or sites). A geospatial developer had queried if this was necessary as the data is inherently spatial and can be queried geospatially.

The group agreed this capability should be used, but for interoperability purposes, not all users of the data will be in a position to do geospatial queries. These users may find the (optional) links between entities helpful. The RelationType also allows specific identification of the relationship. For instance, a link between a Holding and a Point might indicate that the point was the "Health & Safety Contact Point" or the "Milk Collection Point", which might be harder to get from spatial data.
