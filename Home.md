Welcome to the openapi-cloudevents wiki!

[[Work group meeting reports|Meetings]]

# ADR: `service` context attribute

_status_: resolved [issue #24](https://github.com/belgif/openapi-cloudevents/issues/24)

_context_:  **How should the "service" concept be represented in an Asynchronous Message?**

A `service` defines a group of related asynchronous message types, that are, compliant to the Belgif guidelines, defined and versioned together.

Note: The content of an Asynchronous Message (as defined by CloudEvent spec) should be independent of technical exchange protocol i.e. the message should stay the same when exchanged over multiple protocols, or multiple intermediairies. So if `service` is part of the message, it shouldn't have a significance regarding to the technical exchange of the message. An OpenAPI or AsyncAPI description does include these technical exchange protocols, so their may be multiple OpenAPIs/AsyncAPIs for the same `service` but they should reference the same message definitions.

_use cases_ for the service value:

The concept `service` can be used:
- as first level of routing, especially for channels over which messages are exchanged of multiple services
- functional grouping for incident management, troubleshooting, metrics, logs (event types are too fine grained)
- identifier of the message description and the lifecycle (versioning) of their definition
- functional grouping for authorization mgmt or subscriptions

_How to represent the `service`_

Two options:

1. as a context attribute `service` (a custom attribute alongside the CloudEvent standard attributes)
    * it would also be the prefix of the event `type` string, but not as authoritative source. CloudEvent spec defines 'type' as primary routing criteria and recommends reverse DNS, which is why service is included as prefix.
    * 1a) as mandatory attribute
    * 1b) as optional attribute
2. only as prefix of the event `type` attribute
    * 2a) without a special separator, using `.` as for other parts
    * 2b) with a `:` as special separator, allowing easier extraction of the service name

_Evaluation_

* (2+) There's redundancy of `service` within `type`.  Duplicate information may lead to inconsistencies.
* (1+) An explicit field can still be extracted by tooling/middleware that doesn't provide processing (e.g. broker message logs), and is also easier to find for operators that don't know about the guidelines on the `type` prefix
* (2a+) a `.` separator is conform to common practice (though not restricted by spec)
* (2a-) a `.` separator makes it hard to extract the service from the `type` when not knowing the possible `service` values beforehand
  * this _might_ be be the case for metrics and logs
  * I arrived at regexp `^(.*?v\d+)\.` with this type: `org.example.vat.v12.something.v13.somethingelse`
* (1b-) maintaining `service` as optional could become messy for endpoints or applications that accept events from multiple services (e.g. service integrator, batch file exchanges) because there's no guarantee then if it's present so logic can't depend on it
* (1a-) ... but when processing third party CloudEvents that don't follow Belgif guidelines, logic still required to handle messages without `service` 
* (1a-) Size increase of adding `service`: most cases limited impact (percent of total size and compression in storage) but at very high scale can be a cost increase (e.g. uncompressed DB storage)

Other remarks:
* A prefix mapping is most of the time supported for routing, e.g. [the draft subscriptions spec](https://github.com/cloudevents/spec/blob/main/subscriptions/spec.md#324-filters)
* we add additional semantics to the `type` value that's not part of the CloudEvent spec. But it does seem compatible with the CloudEvent spec "SHOULD be prefixed with a reverse-DNS name".

_Conclusion_

The `service` attribute is maintained as REQUIRED.

On the point of size increase: technical solutions could be investigated (e.g. stripping static data when storing, compression, ...) or a motivated deviation (e.g. when messages are scope limited to internal use only; using Asynchronous Message is RECOMMENDED/SHOULD).

It is also easier to relax the guideline later on if we have more insights based on experience, rather than the reverse.

# ADR: Contract of CloudEvent exchanges

_status_: resolved

Requirements ~ OpenAPI for REST:
* documentation for users on event exchanges (endpoints, format, descriptions...)
* validation of messages

**OpenAPI and AsyncAPI**

OpenAPI: only for REST (webhooks or pull based) 
* in case of webhooks: either an OpenAPI of the receiver's REST API (POST operation) OR a producer's OpenAPI with [`webhooks`](https://learn.openapis.org/examples/v3.1/webhook-example.html) (only in OpenAPI 3.1) or [`callbacks`](https://learn.openapis.org/examples/v3.0/callback-example.html#yaml) with an in-API registration of a receiver endpoint URL

AsyncAPI: for any protocol
If multiple protocols are supported:
* in case of structured CloudEvent (i.e. context attributes in JSON format): content definitions in AsyncAPI are shared, `bindings` are specific
* if binary representation (i.e. context attributes in protocol-specific headers): definitions in Async are different per protocol because context attributes have protocol-specific prefixes

**Generic vs specific contract**

Depending on use case, it can be necessary to either:
* use a generic CloudEvent schema that doesn't specify any restrictions on the actual event messages
* use a specific schema that constrains the CloudEvent to the specific events provided (i.e. list of event types, data/data_base64)

generic CloudEvent:
* when there's a generic endpoint supporting multiple different use cases
* the specific events are documented elsewhere then

Specific schemas:

a) to document the specific events exchanged over generic endpoints

b) when there's an endpoint for events (e.g. REST API) that's constrained to events in a single domain (service)
it can be useful then to avoid a split between the event metadata (CloudEvent attribute values, including event types), and the payloads

**WG decision**

Recommend OpenAPI/AsyncAPI to allow a higher level grouping and lifecycle of all event definitions related to a single domain (service). With event data content defined in an OpenAPI schema (for code generation and reuse of belgif). 
Individual JSON schemas are not recommended, as these don't describe the context attributes and don't offer an overview of the domain.

Note: when using the CloudEvents' optional `dataschema` attribute, an a URI fragment could be used to point to a schema defined within an OpenAPI, e.g. :
```
   "dataschema": "https://example.org/eventCatalog/ssin-update-events.yaml#/components/schemas/SsinUpdateEvent"
```

# ADR: Async message model

_status_: resolved

## Scope

Elaborate standards to exchange message asynchronously.
CloudEvents model only events (notifications of occurrences), but don't describe other async exchanges like operations with replies e.g. consultation, modification, ...

## Logical model

![Message exchanges](https://github.com/user-attachments/assets/1f764cff-ce6c-4545-8440-2adb0321b9ab)

The model is derived from the AsyncAPI model, extended with separate types for MessageExchange, Message and MessageDefinition + CloudEvent.

Blue = API contract

Salmon = technical, protocol-related

Yellow = message model with subtypes

_Message_

Data belonging together that is exchanged as a whole. 

Messages are immutable. During a message exchange, all data that has a functional/business meaning is considered part of the message, even if it's encoded in protocol headers. Technical protocol data, that's only meaningful for the transfer itself, isn't considered part of the message.

_MessageDefinition_

The definition of messages with the context of an operation, both functional as representation (schemas)

A MessageDefinition is always part of a single operation, though parts of its definitions like schemas may be reused by other instances.


## Requirements

* Protocol-independent message model (though protocol binding can be specific)
* Routing messages to correct client application(s)
  * routing is expected to be done primarily based on Service and MessageDefinition
* Within an application:
  * trigger appropriate application logic
  * Be able to link a MessageExchange to corresponding MessageDefinition for correct interpretation and deserialization
* Best practices resource-oriented API (REST-like), reuse of models used in REST API and CloudEvents where applicable
* JSON-first for structured data, avoid having to split strings in parts with regexps/templates

## Proposition

Expand use of CloudEvent attributes:
* `type` as identifier for the MessageDefinition
* `id` as message identifier
* `source` - same meaning. An API may enforce restrictions on its value. e.g. for a message sent by a client cross-check its value with authenticated user
* `datacontenttype`  - same meaning
* `specversion` - same meaning or different bc of extensions?

![Resource-oriented messages](https://github.com/user-attachments/assets/7a851f53-f858-4eeb-bb74-61a56671b6ba)

Messages modeled as an execution of an operation on a resource:
* `service` as identifier for Service: ``_serviceName_`.v`_majorVersion_"
* `subject`: identifier of the resource ; but can also be modeled as body property for more complex identifiers (e.g. composite parent/child id) or if subject is sensitive (as not to pass it in protocol headers)
  *  cloudevent `subject` is string value
* `type`: _serviceName_`.v`_majorVersion_`.`_resourceType_[`.`_resourceSubtype_]`.`_method_[`.`_suffix_]
  * _method_: get, create, update (partialUpdate?), delete or custom method (~ controller)
  * _suffix_: `reply` or `problemReply` (can be extended with API-specific suffix e.g. `intermediateReply`)
  * TBD: for events; _method_.suffix = `notify.`_past participle_? (e.g `notify.canceled`)
    * in order to maintain events + commands in same async API
  * _resourceType_ in plural unless a singleton resource (like in REST APIs)
* `relatedto` (name TBD) in case of a reply  message, with the `id` of the request message

Note that _resourceType_ or _method_ aren't added as separated properties; bc there's probably no generic processing based on them (similar as the resource types aren't a specific field in REST APIs either).

Problem messages have same representation as REST (TBD - status codes in payload - also needed in header?)


Example: creation of meeting, with a reply
The default value of `datacontenttype` is `application/json` for CloudEvents JSON Format representation, so can be omitted in some of these examples.

```JSON
{
  "specversion": "1.0",
  "id": "1",
  "service": "be.belgif.meeting.v3",
  "source": "urn:cbe:enterprisenumber:1234567890",
  "type": "be.belgif.meeting.v3.meetings.create",
  "datacontenttype": "application/json",
  "data": {"...":"..."}
}
```

```JSON
{
  "specversion": "1.0",
  "id": "2",
  "service": "be.belgif.meeting.v3",
  "source": "urn:cbe:enterprisenumber:<nsso enterprisenumber>",
  "type": "be.belgif.meeting.v3.meetings.create.reply",
  "datacontenttype": "application/json",
  "relatedto": "1",
  "relatedtosource": "urn:cbe:enterprisenumber:1234567890",
  "subject": "132456",
  "data": {"...":"..."}
}
```

```JSON
{
  "specversion": "1.0",
  "id": "987654-1234-1235-4567489798",
  "service": "be.belgif.meeting.v3",
  "source": "urn:cbe:enterprisenumber:<nsso enterprisenumber>",
  "type": "be.belgif.meeting.v3.meetings.create.problemReply",
  "datacontenttype": "application/problem+json",
  "relatedto": "1",
  "relatedtosource": "urn:cbe:enterprisenumber:1234567890",
  "data": {
     "type": "urn:problem-type:belgif:badRequest",
     "href": "https://www.belgif.be/specification/rest/api-guide/problems/badRequest.html",
     "title": "Bad Request",
     "status": 400,
     "detail":  "The input message is incorrect",
     "instance": "urn:uuid:987654-1234-1235-4567489798",
     "issues": [
       {
        "type": "urn:problem-type:belgif:input-validation:schemaViolation",
        "detail": "examplePropertyWithPattern a2345678901 doesn't match pattern '^\\d{11}$'",
        "in": "body",
        "name": "items[0].examplePropertyWithPattern",
        "value": "a2345678901"
      }
    ]
  }
}
```

Notification of a creation:

```JSON
{
  "specversion": "1.0",
  "id": "4",
  "source": "urn:cbe:enterprisenumber:<nsso enterprisenumber>",
  "service": "be.belgif.meeting.v3",
  "type": "be.belgif.meeting.v3.meetings.notify.created",
  "datacontenttype": "application/json",
  "subject": "132456",
  "data": {"...":"..."}
}
```
