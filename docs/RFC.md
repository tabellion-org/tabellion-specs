```
Document source: Tabellion project                          A. Crommer
Document: draft-tabellion-curriculum-00                     October 2026
Category: Beta specification, not an RFC
```

# Tabellion Skills Curriculum: Data Model and Rules

## Abstract

This document specifies a data model and rules for recording the skills a person has practised over time: the occupations held, the practices of a skill on a concept at an occupation over a period, and the views through which the person exposes part of this record to others. Skills are identified by the European Skills, Competences, Qualifications and Occupations classification (ESCO); concepts and contexts by Wikidata items. The document defines what a server keeping a record and a client using it must do to interoperate.

## Status of This Memo

This document is a beta specification published by the Tabellion project. It is not an RFC. It has not been submitted to any RFC stream, and has not been reviewed by the IETF, the IAB, the IRTF or the Independent Submissions Editor.

Its name follows the Internet-Draft naming convention; the number at the end increases with each published revision. This document may be updated, replaced or obsoleted by other documents at any time.

## Copyright Notice

Copyright (c) 2026 Alban Crommer and the Tabellion authors. This document is licensed under the Creative Commons Attribution 4.0 International licence (CC BY 4.0), <https://creativecommons.org/licenses/by/4.0/>.

## Table of Contents

1. [Introduction](#1-introduction)
   1. [Requirements Language](#11-requirements-language)
2. [Terminology](#2-terminology)
3. [Data Model](#3-data-model)
4. [Rules](#4-rules)
5. [Vocabulary](#5-vocabulary)
6. [HTTP Binding](#6-http-binding)
7. [Conformance](#7-conformance)
8. [Internationalization Considerations](#8-internationalization-considerations)
9. [Security Considerations](#9-security-considerations)
10. [Privacy Considerations](#10-privacy-considerations)
11. [IANA Considerations](#11-iana-considerations)
12. [References](#12-references)

Author's Address

## 1. Introduction

A person's skills are usually recorded in documents written for one reader at a time: a CV, an application form, a yearly review. Each is rewritten from memory, and none can be reused by another system.

This document specifies a record kept for one person and owned by that person. The record is a set of facts: occupations held, and practices of a skill on a concept, in a context, at an occupation, over a period. Facts are added, and reviewed by the person, who can correct any of them. The person exposes part of the record through views, read by others under a grant.

The record does not assess the person. How a level is evaluated, and whether a reader trusts a fact, are outside this document.

### 1.1. Requirements Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC2119] [RFC8174] when, and only when, they appear in all capitals, as shown here.

## 2. Terminology

Person
: The subject of a record, identified by a UUID.

Owner
: The person, acting on their own record.

Record
: The set of facts about one person.

Fact
: An occupation held or a practice. A fact has an author, a recording time and a status.

Occupation held
: An occupation the person held over a period: work, pleasure or study.

Practice
: The statement that the person practised a skill on a concept, in an optional context, at an optional occupation, over a period, at an optional level.

Skill
: An ESCO skill, identified by its URI.

Concept
: What a skill was practised on, identified by one Wikidata item, or composed of several (Section 4.4).

Context
: An optional Wikidata item framing a practice, such as a programming language.

Level
: An integer from 1 to 5 (Section 4.3).

Status
: The review state of a fact: proposed, accepted or rejected.

Completion
: The share of the fields of a fact, or of a record, that are filled (Section 4.7).

Evidence
: Data supporting a fact, such as an excerpt of a CV. Opaque to this specification.

View
: A stored selection of facts and of the fields shown, written by the owner.

Grantee
: A person, an organisation or a system holding a grant.

Reader
: A grantee that reads a record through a view.

Grant
: The permission given by the owner to a grantee: to read one or more views, to propose resources, or both.

Preference
: How the owner likes a server to work for them, such as the languages labels are shown in. Not a fact, and not part of the record.

Consent
: The owner's dated agreement to an act that sends or receives personal data, such as giving a reader access to a view. Kept with the record.

Server
: A system that keeps records and enforces the rules of this document.

Client
: A system that reads or changes a record through a server, for a person: the owner or a grantee. A client application, such as a web interface or a mobile app, is a client.

Application
: A client that runs on another host than the server, such as a mobile app.

## 3. Data Model

Types: `uuid` is a UUID [RFC9562]; `date` is a year, a year and month, or a full date (YYYY, YYYY-MM or YYYY-MM-DD), at the precision its source gives, and stands for the whole year or month it names; a server MUST refuse any other form; a full date MUST exist in the Gregorian calendar; `datetime` is a date-time [RFC3339]; `uri` is an absolute URI [RFC3986]. A field marked optional MAY be absent or null.

### 3.1. Person

| Field | Type | Requirement |
|---|---|---|
| id | uuid, version 4 | required |

A person has no other field. Names and contacts are identities (Section 3.2).

### 3.2. Identity

How a person presents themself to a reader. A server MUST support several identities per person.

| Field | Type | Requirement |
|---|---|---|
| id | uuid | required |
| person | Person id | required |
| label | string | required; a name or a pseudonym |
| contact | string | optional; e.g. an email address |

### 3.3. Common fields of facts

| Field | Type | Requirement |
|---|---|---|
| id | uuid | required |
| person | Person id | required |
| author | uuid | required; who states the fact: the person (the owner), or the grant under which it is proposed |
| recorded | datetime | required |
| status | proposed, accepted, rejected | required |
| evidence | any JSON value [RFC8259] | optional |

### 3.4. Occupation held

| Field | Type | Requirement |
|---|---|---|
| occupation | uri | optional; an ESCO occupation |
| label | string | required; as stated, e.g. "Backend developer" |
| organisation | string | optional; where it was held: an employer, a school, a club, a project or a group |
| kind | work, pleasure, study | required |
| from | date | required |
| to | date | optional; absent: ongoing |
| description | string | optional; free text on what the person did there, such as for a CV. SHOULD be Markdown [COMMONMARK] |

### 3.5. Practice

| Field | Type | Requirement |
|---|---|---|
| skill | uri | required; an ESCO skill |
| concept | Concept (Section 3.6) | required |
| context | uri | optional; a Wikidata item |
| occupation | Occupation held id | optional |
| from | date | required, except on a proposed practice (Section 4.1) |
| to | date | optional; absent: ongoing. A single date: `to` equal to `from` |
| level | integer, 1 to 5 | optional |

### 3.6. Concept

| Field | Type | Requirement |
|---|---|---|
| is | uri | required; a Wikidata item, the genus |
| with | list of uri | required, MAY be empty; Wikidata items that set the concept apart |
| label | string | optional; a name for display |

### 3.7. View

| Field | Type | Requirement |
|---|---|---|
| id | uuid | required |
| person | Person id | required |
| include.occupation_kind | list of kinds | optional; absent: no restriction |
| include.occupation | list of Occupation held ids | optional |
| include.period | from and to, each an optional date | optional |
| include.skill_under | list of uri, ESCO skill groups | optional |
| include.status | list of proposed, accepted | optional; default in Section 4.5 |
| include_facts | list of fact ids | optional; allow list |
| exclude_facts | list of fact ids | optional; deny list |
| show.level | boolean | optional; default true |
| show.evidence | boolean | optional; default false |
| show.description | boolean | optional; default false; the description of occupations held |

### 3.8. Grant and access log

| Field | Type | Requirement |
|---|---|---|
| id | uuid | required |
| views | list of View ids | optional; the views the grantee reads. Absent: no read access |
| propose | `all`, or a list of resources: occupation held, practice | optional; what the grantee may propose. Absent: nothing |
| grantee | string | required |
| identity | Identity id | optional; how the person presents themself to this reader |
| auth | object | required; how the grantee authenticates: a `method` and its parameters. Methods are defined by the HTTP binding |
| status | active, revoked | required |
| expires | datetime | optional |

A grant MUST have `views`, `propose`, or both.

An access log entry holds a grant id, the datetime, and the act: the read of a view, or the proposal of a resource, with its id.

### 3.9. Preference

| Field | Type | Requirement |
|---|---|---|
| scope | `server` | required |
| key | string | required; unique within its scope |
| value | any JSON value [RFC8259] | required |
| updated | datetime | required |

Preferences of scope `server` defined by this document:

| Key | Value |
|---|---|
| languages | list of language tags [BCP47], in the owner's order |

### 3.10. Consent

| Field | Type | Requirement |
|---|---|---|
| id | uuid | required |
| person | Person id | required |
| kind | hosted-terms, grant, proposal | required |
| subject | string | optional; what the consent is for: a URL of terms, or a Grant id. Absent: agreement by default to the whole kind |
| given | datetime | required |
| withdrawn | datetime | optional |

## 4. Rules

### 4.1. Facts

- A record grows by adding facts. A change over time, such as a new level or a new period of practice, MUST be recorded as a new practice: the history of a person's practices is their progress.
- A correction of a wrong fact MUST be made by changing that fact. The fact keeps its id.
- A fact created by anyone other than the owner MUST be created with status proposed.
- A server MUST let the owner create facts with status accepted.
- A server MUST let the owner change any field of any fact in their record, its status included, whatever its current status and author.
- An author other than the owner MAY delete a fact they authored while it is proposed. They MUST NOT change it, or any other fact.
- A server MUST refuse a practice with status accepted and no `from` date.
- A server MUST refuse a fact whose `to` ends before its `from` begins (Section 4.5).
- A server MUST let the owner delete facts. A deleted fact is no longer in the record.
- A server MUST NOT delete an occupation held that practices refer to, unless the owner, in the same operation, moves those practices to another occupation held or deletes them.
- A fact proposed from a source SHOULD hold only what the source states. A field the source does not state, or states unclearly, is left empty: an uncertain fact lacks definitions, and its completion shows it.
- A server MUST store and return evidence unchanged. It does not interpret evidence. Changing a fact does not change its evidence: evidence signed by the fact's author may no longer match the fact.

### 4.2. Identifiers

- A person MUST be identified by a version 4 UUID that never changes. Facts carry only this identifier of the person.
- Skills and occupations MUST be ESCO URIs [ESCO]. Concepts and contexts MUST be Wikidata item URIs [WIKIDATA], in the form `http://www.wikidata.org/entity/Q<n>`; `http://www.wikidata.org` is the canonical protocol and host. A server MAY accept other forms of the same item and stores this one. A client or a server MAY fetch an item from a mirror by replacing the canonical protocol and host.
- Status and kind are exchanged as the names given in Section 3. How a server stores them is not specified.

### 4.3. Levels

| Level | Name | Meaning |
|---|---|---|
| 1 | Basic | requires guidance |
| 2 | Intermediate | autonomous: applies solutions |
| 3 | Experienced | experience: solves problems |
| 4 | Advanced | defines problems |
| 5 | Expert | finds problems |

Who set a level is the author of the fact. How a level is evaluated is outside this document.

### 4.4. Concepts

- A concept that exists as a Wikidata item is given by that item, with an empty `with` list.
- A concept that does not exist in Wikidata is composed: `is` names the closest Wikidata item, and `with` the Wikidata items that set the concept apart. Example: a Kafka pipeline is a pipeline (Q1192422) with Apache Kafka (Q16235208).
- A server MUST NOT accept a concept identified by anything other than Wikidata items.

#### 4.4.1. Human languages

A human language SHOULD be recorded as a practice of the ESCO language skill, with the Wikidata item of the language as concept, over the period the person has used it; for a native language, since birth.

#### 4.4.2. Skills named without a period

A skill named in a source without a period, such as in the summary of a CV, SHOULD be proposed as a practice without a `from` date. The owner sets the date before accepting it (Section 4.1).

### 4.5. Views

- A view selects the facts that match its `include` rules or its `include_facts` list, and do not appear in its `exclude_facts` list. The deny list wins.
- A view without `include` rules selects only its `include_facts`.
- An empty list in a rule matches no fact.
- A rule that does not apply to a kind of fact excludes that fact, such as `skill_under` on an occupation held.
- `include.occupation` and `include.occupation_kind` select the occupation held and the practices at it.
- `include.status` also applies to `include_facts`.
- A fact matches `include.period` if its own period overlaps it. A `from` date is read as the first day it stands for, a `to` date as the last.
- Without `include.status`, a view selects proposed and accepted facts. A view read under a grant selects only accepted facts unless its `include.status` says otherwise.
- Rejected facts are never selected.
- Fields hidden by `show` MUST NOT be returned to a reader.
- A server MUST apply a view by a deterministic filter.
- A server MUST filter facts through the view before any search, count or derived result, and MUST compute derived results only from the facts the view selects. Searching first would reveal hidden facts through scores, counts or truncated lists.
- A view is not a fact. A server MUST let the owner change a view at any time.

### 4.6. Access

- A reader MUST NOT read a record except through a view, under an active grant that has not expired.
- The owner reads the whole record, and any of their views, without a grant.
- A grantee MUST NOT create a resource except of a kind listed in its grant's `propose`, under an active grant that has not expired. A fact so created is proposed (Section 4.1).
- A grant never lets a grantee change a view, a grant, a consent, an identity or a preference.
- A reader sees only the identity chosen in its grant. Only the owner chooses another identity for a resume.
- A server MUST record each read and each proposal under a grant in the access log.
- A server MUST let the owner revoke a grant at any time. A revoked grant gives no further access.

### 4.7. Completion

- The completion of a practice is the share of these fields that are set: `from`, `level`.
- The completion of an occupation held is 1 if its `occupation` is set, 0 otherwise.
- The completion of a record is the average completion of its facts that are not rejected.
- Completion is derived: a server computes it, and does not store it as a fact.

### 4.8. Server authority

- A server MUST check every change it receives against the rules of this document, whatever the client, and MUST refuse a change that breaks them.
- A client MAY keep data, work offline and apply its own rules on the device. Its changes take effect only when the server accepts them.

### 4.9. Preferences

- Preferences are not facts: a server changes them in place and keeps no history.
- Only the owner reads and changes preferences. A grant gives no access to them.
- A server SHOULD limit the size of a value and of a scope. Preferences do not hold documents; a preference MAY refer to one by identifier (an identity, a view).
- When `languages` is set, a server MUST return labels in those languages, in that order, before the languages a client asks for (Section 8).
- A client MAY keep its own preferences instead of the server's. Keeping the two in step is the client's choice.

### 4.10. Consents

- A server MUST record the owner's consent before:
  - it keeps a record under the terms of a hosted service (`hosted-terms`);
  - it gives a reader access to a view (`grant`);
  - it accepts facts proposed by an author other than the owner (`proposal`).
- A consent without a subject agrees by default to every act of its kind. It is a consent like the others, kept with the record.
- Creating a grant with `views` records a `grant` consent, with the grant as subject. Creating a grant with `propose` records a `proposal` consent, with the grant as subject. Revoking the grant withdraws them.
- Withdrawing a consent a grant recorded revokes the grant.
- A server MUST let the owner withdraw a consent at any time. A withdrawn consent allows no further act. A server keeps a withdrawn consent, with its date.

## 5. Vocabulary

The terms of Sections 2 and 3 are exchanged as JSON-LD 1.1 [JSON-LD11]. The context is published with the HTTP binding [TABELLION-API]. Actions use schema.org [SCHEMA-ORG]; identities use vCard [VCARD-RDF].

The IRI of the vocabulary is <https://tabellion.app/vocab#>.

## 6. HTTP Binding

The HTTP binding is described by an OpenAPI contract [OPENAPI], published by the Tabellion project [TABELLION-API]. It interprets this document: it follows its requirements and chooses among its options. Where they disagree, this document prevails.

The binding chooses, among others: JSON-LD responses with the actions available on each resource, problem details [RFC9457] for refused changes, JSON merge patch [RFC7396] for changes to facts, and entity tags for freshness and concurrent changes [RFC9110].

## 7. Conformance

A conforming server implements Sections 3 and 4.

A conforming client sends only changes allowed by Section 4, and handles the refusal of any change.

Test data for conformance, a record and the document it was written from, is published by the Tabellion project [TABELLION-TESTDATA].

## 8. Internationalization Considerations

- Skills, occupations and concepts are identifiers; their labels exist in many languages in ESCO and Wikidata. A server SHOULD return labels in the language the client asks for, after the owner's `languages` when set (Section 4.9).
- Status and kind are names, not text for display; clients translate them.
- Identity labels and occupation labels are free text, in any language.

## 9. Security Considerations

- A grant gives access to one or more views, and to the proposal of the resources it lists. A server MUST check the grant on every read and every proposal, as it can be revoked or expire.
- Evidence is opaque and can come from any author. A client MUST NOT run or render evidence as active content.
- A description is text from any author. A client that renders it as Markdown MUST NOT render raw HTML or run scripts from it.
- A grant's credential is a secret. A server SHOULD NOT keep it in a form a reader could reuse, such as a bearer token in clear.
- A server reachable from a web browser, including one listening on localhost only, can receive requests from any web page the browser opens. A server SHOULD authenticate every request, also on localhost.
- Calls between hosts, from an application to a server, MUST use TLS.
- Facts state what their author claims. This document gives no means to verify a claim; a reader decides whether to trust it.

## 10. Privacy Considerations

- A record describes a person's working life: it is personal data.
- A person is identified by a UUID only. Names and contacts are kept apart, in identities, and given to a reader only through the identity chosen for a grant.
- The person decides what each reader sees; the deny list of a view always wins.
- The access log tells the person who read which view, who proposed what, and when.
- Preferences are personal data, read by the owner only.
- A server MUST NOT send usage data, such as telemetry, to anyone.
- A server MUST NOT send text of a record to a third party without the owner's consent. Fetching a label by its identifier sends no text of the record.

## 11. IANA Considerations

This document has no IANA actions.

## 12. References

### 12.1. Normative References

- [RFC2119] Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14, RFC 2119, March 1997, <https://www.rfc-editor.org/info/rfc2119>.
- [RFC3339] Klyne, G. and C. Newman, "Date and Time on the Internet: Timestamps", RFC 3339, July 2002, <https://www.rfc-editor.org/info/rfc3339>.
- [RFC3986] Berners-Lee, T., Fielding, R., and L. Masinter, "Uniform Resource Identifier (URI): Generic Syntax", STD 66, RFC 3986, January 2005, <https://www.rfc-editor.org/info/rfc3986>.
- [RFC8174] Leiba, B., "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words", BCP 14, RFC 8174, May 2017, <https://www.rfc-editor.org/info/rfc8174>.
- [RFC8259] Bray, T., Ed., "The JavaScript Object Notation (JSON) Data Interchange Format", STD 90, RFC 8259, December 2017, <https://www.rfc-editor.org/info/rfc8259>.
- [RFC9562] Davis, K., Peabody, B., and P. Leach, "Universally Unique IDentifiers (UUIDs)", RFC 9562, May 2024, <https://www.rfc-editor.org/info/rfc9562>.
- [BCP47] Phillips, A., Ed., and M. Davis, Ed., "Tags for Identifying Languages", BCP 47, RFC 5646, September 2009, <https://www.rfc-editor.org/info/rfc5646>.
- [COMMONMARK] MacFarlane, J., "CommonMark Spec", Version 0.31.2, January 2024, <https://spec.commonmark.org/0.31.2/>.
- [ESCO] European Commission, "ESCO: European Skills, Competences, Qualifications and Occupations", <https://esco.ec.europa.eu>.
- [WIKIDATA] Wikimedia Foundation, "Wikidata", <https://www.wikidata.org>.
- [OPENAPI] OpenAPI Initiative, "OpenAPI Specification v3.1.0", February 2021, <https://spec.openapis.org/oas/v3.1.0>.
- [JSON-LD11] Sporny, M., Longley, D., Kellogg, G., Lanthaler, M., Champin, P., and N. Lindström, "JSON-LD 1.1", W3C Recommendation, July 2020, <https://www.w3.org/TR/json-ld11/>.

### 12.2. Informative References

- [RFC7396] Hoffman, P. and J. Snell, "JSON Merge Patch", RFC 7396, October 2014, <https://www.rfc-editor.org/info/rfc7396>.
- [RFC9110] Fielding, R., Ed., Nottingham, M., Ed., and J. Reschke, Ed., "HTTP Semantics", STD 97, RFC 9110, June 2022, <https://www.rfc-editor.org/info/rfc9110>.
- [RFC9457] Nottingham, M., Wilde, E., and S. Dalal, "Problem Details for HTTP APIs", RFC 9457, August 2023, <https://www.rfc-editor.org/info/rfc9457>.
- [SCHEMA-ORG] "Schema.org", <https://schema.org>.
- [TABELLION-API] Tabellion project, "Tabellion HTTP binding: OpenAPI contract and JSON-LD context", <https://github.com/tabellionhq/tabellion/tree/main/api>.
- [TABELLION-TESTDATA] Tabellion project, "Tabellion conformance test data", <https://github.com/tabellionhq/tabellion/tree/main/testdata>.
- [VCARD-RDF] Iannella, R. and J. McKinney, "vCard Ontology - for describing People and Organizations", W3C Interest Group Note, May 2014, <https://www.w3.org/TR/vcard-rdf/>.

## Author's Address

Alban Crommer\
Tabellion project\
URI: <https://github.com/tabellionhq/tabellion>
