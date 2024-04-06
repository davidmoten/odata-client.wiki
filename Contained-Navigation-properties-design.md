Relating to [issue](https://github.com/davidmoten/odata-client/issues/426):

## Requirements

MsGraph v1.0 `message.attachments` is defined in msgraph metadata like this:

```xml
<EntityType Name="message" BaseType="graph.outlookItem" OpenType="true" HasStream="true">
    ...
    <NavigationProperty Name="attachments" Type="Collection(graph.attachment)" ContainsTarget="true"/>
    <NavigationProperty Name="singleValueExtendedProperties" Type="Collection(graph.singleValueLegacyExtendedProperty)" ContainsTarget="true"/>
    ...
</EntityType>
```

At the moment we have a method like `AttachmentCollectionRequest getAttachments()` in `Message` class (MsGraph). It returns a paged collection. `attachments` is not a field in the class. This method works fine for retrieving attachments and for creating new ones (via `AttachmentCollectionRequest.post(attachment)`).

For efficiency reasons we would like
* attachments to be accessible from the Message object so that if a Message is retrieved with `$expand=attachments` query parameter then attachments will come back inside the message json, just one call needed.
* attachments to be specifiable in a Message so that one create call will create the message and associated attachments.

## Design

We'll use this approach:

* using `$expand=attachments` when retrieving Message should bring all attachments across also in the one response. `getAttachments` will return an `AttachmentCollectionRequest` that reuses the locally stored attachments (one page with all results returned). 
* when not using `$expand`:
  * `getAttachments` should retrieve the attachments on-demand, paged. Results will not be cached, calling `getAttachments` again will make another request

How will we know that a Message has been populated via `$expand=attachments`? Suggestion is that the field `attachments` is null if hasn't been expanded. If expanded and empty will be an empty list, otherwise a non-empty list.

Something to ponder, if `$expand=attachments` is used and `getAttachments().post(attachment)` is called should the return of that `post` also use the `$expand=attachments` query parameter or should it be configurable in the `post` call? 

## Plan
* add contained navigational properties as fully-fledged (non-mandatory) fields having `with*` mutators, getters, builder setter methods
* getter for such properties will retain current signature but if field is null will make a network call to bring back the desired response (the field will remain null). If not null then response will wrap the field value.

