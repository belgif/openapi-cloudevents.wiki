## Meeting 2027-02-10

Status update:
* status updates:
  * issues: 1 closed, X new issues (to be updated)
  * rest guide update (upcoming):
    * changes to clarify the use of `dataschema`
* review of pull requests:
  * (upcoming) PR for [#35 length restrictions on context attributes](https://github.com/belgif/openapi-cloudevents/issues/35)
  * (upcoming) PR for [#19 Asynchronous message commands vs long running tasks](https://github.com/belgif/openapi-cloudevents/issues/19)

New issues:
* (to be completed)

Issues to discuss:
* [#53 REST protocol to exchange Async Messages](https://github.com/belgif/openapi-cloudevents/issues/53) - status update
  * describe pros/cons of pull vs push style
  * standardize pull-style
  * standardize webhook

Next WG meeting: ?

## Meeting 2026-11-18

Status update:
* status updates:
  * issues: 4 closed, no new issues
  * rest guide was updated on 2026-09-28:
    * distinguish between event, command and query archetypes
    * update rule [[async-svctype]](https://www.belgif.be/specification/rest/api-guide/events.html#rule-async-svctype): new naming convention of type
    * update rule [[async-ctxt]](https://www.belgif.be/specification/rest/api-guide/events.html#rule-async-ctxt): specversion attribute and handling unknown context attributes
    * new rule [[async-prbl]](https://www.belgif.be/specification/rest/api-guide/events.html#rule-async-prbl): problem replies
    * new rule [[async-size]](https://www.belgif.be/specification/rest/api-guide/events.html#rule-async-size): size of Asynchronous Messages and the claim check pattern
* review of pull requests:
  * [PR rest-guide #303](https://github.com/belgif/rest-guide/pull/303) for [#34 Clarify the use of `dataschema`](https://github.com/belgif/openapi-cloudevents/issues/34)

New issues:
* no new issues

Issues discussed:
* [#35 length restrictions on context attributes](https://github.com/belgif/openapi-cloudevents/issues/35)
* [#38 `type` for unroutable messages](https://github.com/belgif/openapi-cloudevents/issues/38)
* [#19 Asynchronous message commands vs long running tasks](https://github.com/belgif/openapi-cloudevents/issues/19)
* [#53 REST protocol to exchange Async Messages](https://github.com/belgif/openapi-cloudevents/issues/53) - status update

Next WG meeting: 2027-10-02

## Meeting 2026-09-16

Status update:
* status updates:
  * issues: 2 closed, 1 new issue
  * openapi-cloudevents v1.1.0 is released
* pull requests reviewed:
  * [#284 `type` naming convention](https://github.com/belgif/rest-guide/pull/284) - also plural vs singular to discuss
  * [#285 Specify specversion attribute and handling unknown attributes](https://github.com/belgif/rest-guide/pull/285)
    *  + [#302 Generalize API versioning](https://github.com/belgif/rest-guide/pull/302)
  * [#286 Size of an async message](https://github.com/belgif/rest-guide/pull/286)
  * [#287 Problem replies](https://github.com/belgif/rest-guide/pull/287)

New issue:
* [#53 REST protocol to exchange Async Messages](https://github.com/belgif/openapi-cloudevents/issues/53)

Issues discussed:
* [#35 length restrictions on context attributes](https://github.com/belgif/openapi-cloudevents/issues/35)
* [#34 Clarify the use of `dataschema`](https://github.com/belgif/openapi-cloudevents/issues/34)
* [#53 REST protocol to exchange Async Messages](https://github.com/belgif/openapi-cloudevents/issues/53)

Next WG meeting: 18/11/2026

## Meeting 2026-05-20

Status update:
* status updates:
  * issues: 2 closed, 7 new issues
    * closed: #24 (service attribute), #18 (out-of-order processing)
  * openapi-cloudevents v1.0.0 (and v1.0.1) is released
  * REST guide was updated (v2026-04) with many changes in the async chapter
  * taskforce EDA
* pull requests:
  * [#31 update examples](https://github.com/belgif/openapi-cloudevents/pull/31)
* new issues (to be completed)
  * [#32 naming convention for `type`](https://github.com/belgif/openapi-cloudevents/issues/32)
  * [#34 usage of `dataschema`](https://github.com/belgif/openapi-cloudevents/issues/34)
  * [#35 length restrictions on context attributes](https://github.com/belgif/openapi-cloudevents/issues/35)
  * [#36 max size of async msg](https://github.com/belgif/openapi-cloudevents/issues/36)
  * [#37 problem response for request/reply](https://github.com/belgif/openapi-cloudevents/issues/37)
  * [#38 problem response when `service` or `type` not found](https://github.com/belgif/openapi-cloudevents/issues/38)
  * [#42 validation of `specversion`](https://github.com/belgif/openapi-cloudevents/issues/42)

Issues discussed:
* [#42 validation of `specversion`](https://github.com/belgif/openapi-cloudevents/issues/42)
* [#32 naming convention for `type`](https://github.com/belgif/openapi-cloudevents/issues/32)
* [#36 max size of async msg](https://github.com/belgif/openapi-cloudevents/issues/36)
* [#37 problem response for request/reply](https://github.com/belgif/openapi-cloudevents/issues/37)
* [#38 problem response when `service` or `type` not found](https://github.com/belgif/openapi-cloudevents/issues/38)

Next WG: 2026-09-16

## Meeting 2026-03-11
Status update:
* status of issues: no closed or new issues 

Issues to discuss:
* Final review of PRs for [#8](https://github.com/belgif/openapi-cloudevents/issues/8) Batch file format
* [#24 `service` context attribute](https://github.com/belgif/openapi-cloudevents/issues/24)
* [PR #273](https://github.com/belgif/rest-guide/pull/273) Clarify identity of a message
* [#18](https://github.com/belgif/openapi-cloudevents/issues/18) Idempotent out-of-order processing
* [#19 Long-running tasks vs events/asynchronous messages](https://github.com/belgif/openapi-cloudevents/issues/19)
* [#20 codegen issue with multiple inheritance](https://github.com/belgif/openapi-cloudevents/issues/20)

## Meeting 2026-01-14
Status update:
* REST guide update 2025-11-24 with new guidelines on CloudEvents and OpenAPI/AsyncAPI 
* schemas changed for 'AsynchronousMessage' and inheritance structure
* 3 issues closed (#7 message model, #10 versioning, #11 contract)
* new issues:
  * [#19 Long-running tasks vs events/asynchronous messages](https://github.com/belgif/openapi-cloudevents/issues/19)
  * [#20 codegen issue with multiple inheritance](https://github.com/belgif/openapi-cloudevents/issues/20)
  * [#24 `service` context attribute](https://github.com/belgif/openapi-cloudevents/issues/24)

Issues discussed:
* Review of PRs for [#8](https://github.com/belgif/openapi-cloudevents/issues/8) Batch file format
* [#24 `service` context attribute](https://github.com/belgif/openapi-cloudevents/issues/24)

## Meeting 2025-10-01
Status update:
* REST design WG: modeling of inheritance/composition added to REST guide
* [#2](https://github.com/belgif/openapi-cloudevents/issues/2) and [PR #6](https://github.com/belgif/openapi-cloudevents/pull/6) extensible cloudevents schema => merged and closed

Issues discussed:
* reviewed [rest-guide PR #238](https://github.com/belgif/rest-guide/pull/238) for [#11](https://github.com/belgif/openapi-cloudevents/issues/11) Event/Async contracts
  * also includes changes for [#10](https://github.com/belgif/openapi-cloudevents/issues/10) Versioning
* [#7](https://github.com/belgif/openapi-cloudevents/issues/7) Message model
* [#8](https://github.com/belgif/openapi-cloudevents/issues/8) Batch file format
* [#18](https://github.com/belgif/openapi-cloudevents/issues/18) Idempotent out-of-order processing -> to continue next meeting

## Meeting 2025-08-06
Status update:
* [PR #1](https://github.com/belgif/openapi-cloudevents/pull/1): resolves #5 cloudevents schema - merged
* REST design WG: discussion started on modeling of inheritance/composition + feedback on initial schemas (continued in #2)

Issues to discuss:

* [#2](https://github.com/belgif/openapi-cloudevents/issues/2) and [PR #6](https://github.com/belgif/openapi-cloudevents/pull/6) extensible cloudevents schema
* [#11](https://github.com/belgif/openapi-cloudevents/issues/11) Event/Async contracts and [rest-guide PR #238](https://github.com/belgif/rest-guide/pull/238)
* [#7](https://github.com/belgif/openapi-cloudevents/issues/7) Message model
* [#10](https://github.com/belgif/openapi-cloudevents/issues/10) Versioning
* [#8](https://github.com/belgif/openapi-cloudevents/issues/8) Batch file format

## Meeting 2025-06-04
Status update:
* create new repo openapi-cloudevents  => done
* [#5](https://github.com/belgif/openapi-cloudevents/issues/5) cloudevents schema: restrict additionalProperties allowed types based on spec + verify if works with code generation -> see [PR #1](https://github.com/belgif/openapi-cloudevents/pull/1)
* add clear reference to CloudEvents spec version that the schema supports => done in PR #1
* [#2](https://github.com/belgif/openapi-cloudevents/issues/2) CloudEvents composable schema: look into solution for code generation when combining with specific 'type' and 'data' schemas with 'allOf' (duplicate attributes with inheritance). If none found, work out variant of schemas without these properties => see [PR #6](https://github.com/belgif/openapi-cloudevents/pull/6)
* work out proposals around cloudevents best practices: e.g. event type naming convention, 1 schema per event type, versioning, should receivers ignore unknown event types for better event evolvability ? => discussion in [#7](https://github.com/belgif/openapi-cloudevents/issues/7) + proposition in wiki + issue + [#10](https://github.com/belgif/openapi-cloudevents/issues/10) on versioning
* file format for cloudevents batch exchanges => created [#8](https://github.com/belgif/openapi-cloudevents/issues/8)
* created [#11](https://github.com/belgif/openapi-cloudevents/issues/11) on how to manage event/async contracts

Issues to discuss:
* [#1](https://github.com/belgif/openapi-cloudevents/pull/1) and [PR #1](https://github.com/belgif/openapi-cloudevents/pull/1): cloudevents schema
* [#2](https://github.com/belgif/openapi-cloudevents/issues/2) and [PR #6](https://github.com/belgif/openapi-cloudevents/pull/6) extensible cloudevents schema
* [#11](https://github.com/belgif/openapi-cloudevents/issues/11) Event/Async contracts
* [#7](https://github.com/belgif/openapi-cloudevents/issues/7) Message model
* [#10](https://github.com/belgif/openapi-cloudevents/issues/10) Versioning
* [#8](https://github.com/belgif/openapi-cloudevents/issues/8) Batch file format

## Meeting 2025-04-23
Decided to: 
* create new repo openapi-cloudevents 
* restrict additionalProperties allowed types based on spec + verify if works with code generation
* add clear reference to CloudEvents spec version that the schema supports
* look into solution for code generation when combining with specific 'type' and 'data' schemas with 'allOf' (duplicate attributes with inheritance). If none found, work out variant of schemas without these properties