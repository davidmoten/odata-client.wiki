As mentioned in this project README.md I found progress very slow in the development of the capability and usability of the [*msgraph-sdk-java*](https://github.com/microsoftgraph/msgraph-sdk-java) library.

Here's a quick summary of the problems in *msgraph-sdk-java* that are solved by *odata-client-msgraph*:

* inheritance is not modelled in the generated code in *msgraph-sdk-java* so to get an `Attachment` as an `ItemAttachment` requires an extra call to the api. With *odata-client-msgraph* you just cast the returned object.
* patch of an object requires reload with just changing field mentioned in `.select` option or nulling of other fields (how do you null a field in a patch!). With *odata-client-msgraph*: `object.withName("fred").patch()`
* All domain objects in `msgraph-sdk-java` API are mutable and offer field access (no setters or getters). The clunkiness of `patch` is a consequence (you can't use immutability to record what has changed exactly). 
* The domain objects could have been immutable (for the well-known advantages). Domain objects in *odata-client-msgraph* are immutable.
* No support is available for a beta client because of the lack of flexibility in the design of the generator and the client (*odata-client* generates from any odata metadata service (not all features supported of course) and so only a small amount of extra work was required to support the beta endpoint as well (*odata-client-msgraph-beta*).


