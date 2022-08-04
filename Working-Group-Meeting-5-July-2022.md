We started with a recap of the last meeting, referring to issues [#39](https://github.com/Datalinker-Org/Geospatial/issues/39) and [#41](https://github.com/Datalinker-Org/Geospatial/issues/41). This covered the WorkOrderResource, WorkItemResource, WorkItemOperation, MachineResource, ImplementResource from the aspect of planning a work operation or event.

* We then referred to the model diagram. We mentioned WorkItemOperationType with the addition of an excluded geometry as was discussed in the previous meeting.

* We then discussed the use of the WorkRecord to capture the data from something that was actually done. 

* We added in an Environment entity which is not clearly defined in AgGateway, we need to propose what we think this data represents.

* A work record can have multiple operations. We can summarise the geometry for the operation and have logged geometry which would be the actual measurements for an operation broken down into segments. Logged metrics then aligns with each logged geometry with the details of that operation, eg width, depth, rate etc.

* We discussed what latency might represent and how it could be used.

* Withholding or withdrawal period was brought up, if there is a minimum time between applications, how can we represent that.

* In discussing the logged metrics, the possibility of individual spray nozzles having variable rates was brought up.

* We included other resources (such as people) to the operation record.

* We then discussed OperationProducttype, ProductReferenceType, ProductComponent and Ingredient.

* We need to do some more work around the rate of parts of a product. Eg the application rate might be in L/m but the product concentration is in g/L.

All of the ideas discussed were added as notes to the diagram.

[Geospatial Operations Diagram](https://github.com/Datalinker-Org/Geospatial/blob/master/wiki-content/Geospatial%20Field%20Operations%202022-07-05-Feedback%20from%20Geospatial%20Group.png)

This was our last scheduled meeting in the series. We want to keep the conversation moving forward so would like people to be referring to GitHub and make continue to make contributions.

We mentioned the APIs that Rezare is working on for integration of data and if anyone is interested in testing out some integrations (even if it is not long term) to contact Andrew.
