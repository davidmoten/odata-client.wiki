Relating to issue #426:

## Design

message.attachments is defined in msgraph metadata like this:

```xml
<EntityType Name="message" BaseType="graph.outlookItem" OpenType="true" HasStream="true">
    ...
    <NavigationProperty Name="attachments" Type="Collection(graph.attachment)" ContainsTarget="true"/>
    ...
</EntityType>
```

At the moment we have a method like `AttachmentCollectionRequest getAttachments()` in `Message` class (MsGraph). It returns a paged collection. `attachments` is not a field in the class. This method works for retrieving attachments and for creating new ones (via `AttachmentCollectionRequest.post(attachment)`).

However, for efficiency reasons we would also like for `attachments