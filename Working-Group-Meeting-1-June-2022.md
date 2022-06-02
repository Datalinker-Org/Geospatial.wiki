In preparation for this meeting we asked participants to look at the issues in GitHub.

[#36](https://github.com/Datalinker-Org/Geospatial/issues/36) ISO 191115 (in case you have any comments)

[#37](https://github.com/Datalinker-Org/Geospatial/issues/37) Checksums or digital signatures (do we need this yet?)

[#41](https://github.com/Datalinker-Org/Geospatial/issues/41) WorkOrder and WorkItem observations to align land activities with ADAPT. Feedback needed.

We gave a quick mention of the open issues in GitHub, the pull requests that have been reviewed and related issues that have been closed.
We are waiting on feedback from participants on issue #37 Add support for signing or checksums of elements to confirm validity.

The agenda today is to look at issue #41 and Recording of past activities or work on spatial features.

## 1. Recording observations on spatial features [Issue #41](https://github.com/Datalinker-Org/Geospatial/issues/41)
We referred to the class diagram based on ADAPT. The parts of the diagram in red/pink are what we are suggesting. 

a. Looking at the ObservationType class – can we extend it to include specific observation types such as wildlife, crop measurements and pasture cover. Also, can we include a set of values as part of the observation, eg a single measurement or recording of multiple species of wildlife etc.

b. The following classes that extend from ObservationType, WorkItemResource and WorkOrderResource can be used for work orders and operations for applications or treatments for a feature. The WorkItemOperationType then includes the geospatial information for the activity.

Comments from participants: 
* Separating the planned work from the actual work is important.
* Having the geospatial data for an observation is key for identifying areas that should be excluded.

We gave two options regarding the exclusion areas, one that the data is kept separate and we figure out how to represent it. The second that the geospatial data for the work has the exclusion areas already removed from it.

This conversation lead to the need to be able to overlay the geospatial data for hazards or other features that should be excluded from an activity, for example an exclusion zone for a fertilizer application. Its important to highlight areas that should be avoided to the machine operator.

## 2. Recording product details for an observation/activity
Using the OperationProductType class ADAPT only references individual products and doesn’t really address mixtures of fertilizer or spray treatments. We need to do more work around mixed products and how we want to capture them. 

One example of this is withholding periods that may vary within a mixed application.

Some challenges that were mentioned: 
* Matching products between organisations.
* Accurately recording variable rates of an application.

## 3. Recording of actuals using a WorkRecordResource class (Not currently on the diagram but is supported by the ADAPT model).
In the class diagram we are referring to the work item operation type being used for recording the actual work.

We would like feedback on capturing variable rates which is not well specified in the AgGateway specs.  In one of the example files we received there were a set of operations which each had a geometry.  We interpreted that there was also a set of values that don’t follow the GeoJSON standard but were essentially a pair of points and a rate that was applied between those two points.  Is there a better way to represent this data?

## Tasks for participants
Feedback on how your own data will fit into this model, what is missing? Add any suggestions or comments to [Issue #41](https://github.com/Datalinker-Org/Geospatial/issues/41) 

Feedback on [Issue #36](https://github.com/Datalinker-Org/Geospatial/issues/36) and [Issue #37](https://github.com/Datalinker-Org/Geospatial/issues/37).

### Next steps
We will skip the meeting planned for 14 June and add on another meeting in 4 weeks time.

We would also like to plan a get together. We will circulate a poll to get some response on people’s preferences on meeting up.

We may also plan something for Fielddays.

