# Employment Record 4.6.2

**Model ID**: `dm-ihhsx94h36cs2q0xjq7jvdzy`
**Project**: Cordova
**Description**: Track employment relationships between persons and businesses in Cordova.

### Dublin Core Metadata
- **Subject**: Employment Registry
- **Language**: en-US
- **Rights**: CC-BY http://creativecommons.org/licenses/by/3.0/
- **Coverage**: Universal
- **Publisher**: Axius SDC, Inc.

## Package Contents

The XML and JSON files are one Governed Data Record in two serializations: one record of data,
validated against this published model, carrying its own definitions, provenance and governance.

- `dm-ihhsx94h36cs2q0xjq7jvdzy.xsd` -- XML Schema Definition (data model structure)
- `dm-ihhsx94h36cs2q0xjq7jvdzy.xml` -- XML instance example with sample data
- `dm-ihhsx94h36cs2q0xjq7jvdzy-instance.json` -- JSON instance example (same structure as XML)
- `dm-ihhsx94h36cs2q0xjq7jvdzy.jsonld` -- JSON-LD semantic schema description
- `dm-ihhsx94h36cs2q0xjq7jvdzy.html` -- Human-readable model documentation
- `dm-ihhsx94h36cs2q0xjq7jvdzy_shacl.ttl` -- SHACL shapes for validating record RDF
- `dm-ihhsx94h36cs2q0xjq7jvdzy.ttl` -- RDF triples extracted from XSD (Turtle format)
- `dm-ihhsx94h36cs2q0xjq7jvdzy.rdf` -- RDF triples extracted from XSD (RDF/XML format)
- `dm-ihhsx94h36cs2q0xjq7jvdzy.gql` -- GQL CREATE statements for property graph databases
- `SHACL_README.md` -- SHACL usage guide
- `README-AI-PROMPT.md` -- This file

## XML Template Placeholders

The XML instance file (`dm-ihhsx94h36cs2q0xjq7jvdzy.xml`) is a **maximal template** containing every
element defined in the schema. Placeholder markers indicate where data should go:

- **`_PH_`** -- Required placeholder. This element MUST be replaced with valid data
  matching the schema constraints.
- **`_OPT_PH_`** -- Optional placeholder. This element CAN be replaced with data,
  or the entire enclosing element can be removed from the instance.
- **Fixed values** (labels, language, encoding) are pre-filled from the schema and
  should be kept as-is.

When using this template with an AI assistant, instruct it to:
1. Replace all `_PH_` markers with appropriate data
2. Replace `_OPT_PH_` markers with data or remove the element
3. Keep all fixed values unchanged

## Component Inventory

| Label | Type | CT ID | Constraints |
|-------|------|-------|-------------|
| **Employment Governed Record** | Cluster | `ooo3bl670govozsk3o8qsj4i` | 1 components; 4 sub-cluster(s) |
|   Digital Signature Proof | XdFile | `d8d8nd0kjgn0hv10sdi29g1j` | -- |
|   **Audit Event** | Cluster | `aozkd96zk9u4t9z05668k8l1` | 13 components |
|     Audit Agent Reference | XdString | `lbz0n3t5ggbamot6ktib1vd0` | maxLen=2000; pattern=`\S+` |
|     Audit Entity Reference | XdString | `dl72d4nnlio02iw0arfyf8b8` | maxLen=2000; pattern=`\S+` |
|     Audit Event Identifier | XdString | `wajedlimje6qywslsmgjf7yu` | maxLen=255 |
|     Data Subject Reference | XdString | `qu30uaogycv7p18tb58alubk` | maxLen=2000; pattern=`\S+` |
|     On Behalf Of Reference | XdString | `lgam25khvx0jgajxrp2nc5mv` | maxLen=2000; pattern=`\S+` |
|     System Identifier | XdString | `cdbzc0blnnj8q2bjxrk5zz5c` | maxLen=255 |
|     System Location Name | XdString | `eh0rrl3vu0lppj2gsx75bdz2` | maxLen=255 |
|     Audit Event Action | XdToken | `onf0uh541aijlr6j5b2q05l3` | 5 enum(s) |
|     Audit Event Outcome | XdToken | `ksobwkqrx6rblj6czeahefbp` | 4 enum(s) |
|     Confidentiality | XdToken | `yncglp51maok8xs5qsppaomb` | 6 enum(s) |
|     Provenance Agent Type | XdToken | `cf1cwvvronw7zbzjor4mu4fd` | 13 enum(s) |
|     Purpose of Use | XdToken | `xy4wnrskgkbpj03g519g6yqh` | 11 enum(s) |
|     Audit Recorded At | XdTemporal | `xhwniq5a43lg0f3e8yu7bydv` | -- |
|   **Employment Record** | Cluster | `n9bp8mjow04cyoduiosd3vni` | 4 components; 2 sub-cluster(s) |
|     Business Registry Number | XdString | `varefyvuymkkvomolxd2cm16` | exactLen=10; pattern=`BIZ-[0-9]{6}` |
|     National ID (CID) | XdString | `fqp0tz4huaky1x4ube9aqoij` | exactLen=16; pattern=`COR-(AL|BR|CE)0[1-3]-[0-9]{6}` |
|     City | XdToken | `hwhzdmk0gg8aytjiisot0aml` | 9 enum(s) |
|     Province | XdToken | `zbtauckr6lu51mrs65dw0t0u` | 3 enum(s) |
|     **Compensation** | Cluster | `dcm3xrdkiv22kjv0ma8zq278` | 2 components |
|       Pay Frequency | XdToken | `uwpnb9lqletv7ay8iguxrh3g` | 3 enum(s) |
|       Salary Amount | XdQuantity | `p5xht6yt6zatth2qi5ptyxns` | at least 0, 12 total digits, 2 decimal places; units=Cordova Córdoba (COR) |
|     **Employment Association** | Cluster | `cklfnumc13bnqr8nkla5j1j8` | 17 components; 1 sub-cluster(s) |
|       Employee Full Time Indicator | XdBoolean | `m9j6mlcgmbmijzdnbvup1ipc` | -- |
|       Employee Pay Hourly Indicator | XdBoolean | `sorxqbcl704sxkzfooytxf3b` | -- |
|       Employee Supervisor Indicator | XdBoolean | `gco9v72etkdffpi0mgnm17kp` | -- |
|       Employee Contact Information Reference | XdString | `i6nml33wrow6itc6b7ngtuuk` | maxLen=2000; pattern=`\S+` |
|       Employee Identification | XdString | `kv15ryva18ye2phbhg3bd526` | maxLen=64 |
|       Employee Occupation | XdString | `q8on84zad80xq9t3k3iwqmr6` | maxLen=4000 |
|       Employee Rank | XdString | `ynp5plmoz3rkkgpt3kncshva` | maxLen=4000 |
|       Employee Reference | XdString | `o5a3z4bft7ft8f23c9h50kkj` | maxLen=2000; pattern=`\S+` |
|       Employee Shift | XdString | `w52slhw869rlbwyser9lk0a9` | maxLen=4000 |
|       Employee Supervisor Reference | XdString | `v0h3csh7zsrgjs0tkagk3p88` | maxLen=2000; pattern=`\S+` |
|       Employer Reference | XdString | `slcqelwb8s3b5e35sb69zpmy` | maxLen=2000; pattern=`\S+` |
|       Employment Location Reference | XdString | `l6uho31mp3yf4rnjl0mkkdfa` | maxLen=2000; pattern=`\S+` |
|       Employment Status | XdString | `ac1by9lgaf4mfphbqc47vq8j` | maxLen=255 |
|       Employee Hours Daily Quantity | XdQuantity | `ss4sf2ejaobjnhn6wyg9h27q` | 12 total digits, 4 decimal places; units=Time Units |
|       Employee Hours Weekly Quantity | XdQuantity | `vf1bfttkrc7iqxk1vvbkusck` | 12 total digits, 4 decimal places; units=Time Units |
|       Employment Pay Rate Amount | XdQuantity | `akqa89mebjli9l9x1bar136t` | at least 0, 14 total digits, 2 decimal places; units=Currency |
|       Employment Length Duration | XdTemporal | `kunk3k1kwawnazioh2bpk8uv` | -- |
|       **Employment Position** | Cluster | `k9s9imr5w7sfgaufkjjei5ww` | 10 components |
|         Employment Position Essential Indicator | XdBoolean | `nd1wbb7wol3hisrqbb4qmpx0` | -- |
|         Employment Position Temporary Indicator | XdBoolean | `r5draolqjc1faebb1b2muf1q` | -- |
|         Employment Position Department Name | XdString | `zjzgcttlhv481foqebxkhjmc` | maxLen=255 |
|         Employment Position Duty | XdString | `fnprakgzijk3jntjd74tye9i` | maxLen=4000 |
|         Employment Position Identification | XdString | `s1nplcdcembqd2tymnntm3h5` | maxLen=64 |
|         Employment Position Location Reference | XdString | `wf7trxaei5u2a4j1p3iq3gmc` | maxLen=2000; pattern=`\S+` |
|         Employment Position Name | XdString | `t92zapl4t2pyqgnc92og8vd1` | maxLen=255 |
|         Employment Position Required Education | XdString | `sjeyceyftxpz8upsy5cszbdu` | maxLen=4000 |
|         Employment Position Required Job Skill | XdString | `tfblq1foaf774x6d0b5ii5fi` | maxLen=4000 |
|         Employment Position Basis Code | XdToken | `bmnss1aw7z1cbb03n44ztvjy` | 3 enum(s) |
|   **PROV Activity** | Cluster | `obi1l10rrrw70oquyiq2w5xe` | 15 components |
|     Activity Description | XdString | `urbto5aks1vceh8evrhzziep` | maxLen=4000 |
|     Activity Identifier | XdString | `yfhcn4ujfgqko6zd1j0iodjz` | maxLen=255 |
|     Activity Label | XdString | `xtl5i6u2xoz0f2eelyv5rmg0` | maxLen=255 |
|     Activity Location | XdString | `ap28gmkpaudhgotuoug0ufzv` | maxLen=255 |
|     Activity Type | XdString | `rroiv41j2gljpn25ivl25i02` | maxLen=255 |
|     Error Message | XdString | `ithawno454b9s0icatoz70kg` | maxLen=4000 |
|     Had Plan Reference | XdString | `y6gmgdstub2r1k1rm565awtk` | maxLen=2000; pattern=`\S+` |
|     Used Entity Reference | XdString | `vutnulo7rwl7cjvmbj1adprz` | maxLen=2000; pattern=`\S+` |
|     Was Associated With Reference | XdString | `e81q10qaepnka2jia3apted1` | maxLen=2000; pattern=`\S+` |
|     Was Ended By Reference | XdString | `vebq05x1azwstngz1fiuipxe` | maxLen=2000; pattern=`\S+` |
|     Was Informed By Reference | XdString | `xuup8sfy7ed8noq4ilzsdzql` | maxLen=2000; pattern=`\S+` |
|     Was Started By Reference | XdString | `z6b6bm8vwva4qxaylwunz5im` | maxLen=2000; pattern=`\S+` |
|     Activity Status | XdToken | `ekmosaqqds7ibefqlxfms6pr` | 6 enum(s) |
|     Ended At | XdTemporal | `fwffccxv8esthcgff02lf1z3` | -- |
|     Started At | XdTemporal | `jzo85vycye8l4vdshgrgpbm1` | -- |
|   **PROV Agent** | Cluster | `vo10c7o9j3d7zwhuebsr6wxt` | 9 components |
|     Acted On Behalf Of Reference | XdString | `g59d6kmh6yzt1o2ljjbwd1m1` | maxLen=2000; pattern=`\S+` |
|     Agent Description | XdString | `lhttl1j5dijqwitqrsiwf3n2` | maxLen=4000 |
|     Agent Email | XdString | `bvxa7u1gx89nrlyjl4l0x4rb` | maxLen=255 |
|     Agent Identifier | XdString | `e2oitaxu8qmc3tmv354ytkz7` | maxLen=255 |
|     Agent Name | XdString | `zgnshka17odaq1oroprf59uq` | maxLen=255 |
|     Agent Organization Name | XdString | `diazzuoyvp2ahyt34za2oct8` | maxLen=255 |
|     Software Name | XdString | `z11a8fxljsa85hl9vya7oxds` | maxLen=255 |
|     Software Version | XdString | `tyqb17v2attbuu35cvpd07vy` | maxLen=60 |
|     PROV Agent Type | XdToken | `zqe8l1nwljmettzojqus9hut` | 3 enum(s) |

## Structural Hierarchy

```
DM: Employment Record 4.6.2
  [Cluster] Employment Governed Record
    [XdFile] Digital Signature Proof
    [Cluster] Audit Event
      [XdString] Audit Agent Reference
      [XdString] Audit Entity Reference
      [XdString] Audit Event Identifier
      [XdString] Data Subject Reference
      [XdString] On Behalf Of Reference
      [XdString] System Identifier
      [XdString] System Location Name
      [XdToken] Audit Event Action
      [XdToken] Audit Event Outcome
      [XdToken] Confidentiality
      [XdToken] Provenance Agent Type
      [XdToken] Purpose of Use
      [XdTemporal] Audit Recorded At
    [Cluster] Employment Record
      [XdString] Business Registry Number
      [XdString] National ID (CID)
      [XdToken] City
      [XdToken] Province
      [Cluster] Compensation
        [XdToken] Pay Frequency
        [XdQuantity] Salary Amount
      [Cluster] Employment Association
        [XdBoolean] Employee Full Time Indicator
        [XdBoolean] Employee Pay Hourly Indicator
        [XdBoolean] Employee Supervisor Indicator
        [XdString] Employee Contact Information Reference
        [XdString] Employee Identification
        [XdString] Employee Occupation
        [XdString] Employee Rank
        [XdString] Employee Reference
        [XdString] Employee Shift
        [XdString] Employee Supervisor Reference
        [XdString] Employer Reference
        [XdString] Employment Location Reference
        [XdString] Employment Status
        [XdQuantity] Employee Hours Daily Quantity
        [XdQuantity] Employee Hours Weekly Quantity
        [XdQuantity] Employment Pay Rate Amount
        [XdTemporal] Employment Length Duration
        [Cluster] Employment Position
          [XdBoolean] Employment Position Essential Indicator
          [XdBoolean] Employment Position Temporary Indicator
          [XdString] Employment Position Department Name
          [XdString] Employment Position Duty
          [XdString] Employment Position Identification
          [XdString] Employment Position Location Reference
          [XdString] Employment Position Name
          [XdString] Employment Position Required Education
          [XdString] Employment Position Required Job Skill
          [XdToken] Employment Position Basis Code
    [Cluster] PROV Activity
      [XdString] Activity Description
      [XdString] Activity Identifier
      [XdString] Activity Label
      [XdString] Activity Location
      [XdString] Activity Type
      [XdString] Error Message
      [XdString] Had Plan Reference
      [XdString] Used Entity Reference
      [XdString] Was Associated With Reference
      [XdString] Was Ended By Reference
      [XdString] Was Informed By Reference
      [XdString] Was Started By Reference
      [XdToken] Activity Status
      [XdTemporal] Ended At
      [XdTemporal] Started At
    [Cluster] PROV Agent
      [XdString] Acted On Behalf Of Reference
      [XdString] Agent Description
      [XdString] Agent Email
      [XdString] Agent Identifier
      [XdString] Agent Name
      [XdString] Agent Organization Name
      [XdString] Software Name
      [XdString] Software Version
      [XdToken] PROV Agent Type
```

## Semantic Links

| Component | Predicate | Object URI |
|-----------|-----------|------------|
| Employment Governed Record | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Governed Record | `dcterms:source` | `https://github.com/Axius-SDC/CordovaOS` |
| Employment Governed Record | `dcterms:identifier` | `https://axius-sdc.com/library/cordova/employment-governed-record` |
| Employment Governed Record | `skos:exactMatch` | `http://www.w3.org/ns/prov#Entity` |
| Employment Governed Record | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-yvrraaj5odzw89vju00pnmxr` |
| Digital Signature Proof | `rdfs:isDefinedBy` | `https://www.w3.org/TR/vc-data-model/#credentials` |
| Digital Signature Proof | `rdfs:isDefinedBy` | `https://www.wikidata.org/wiki/Q220849` |
| Digital Signature Proof | `skos:broadMatch` | `http://www.w3.org/ns/prov#Entity` |
| Digital Signature Proof | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-gug5dhtqfv7exbgmm2raxpkq` |
| Audit Event | `dcterms:publisher` | `https://axius-sdc.com` |
| Audit Event | `dcterms:source` | `http://hl7.org/fhir/R4/` |
| Audit Event | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/audit-event` |
| Audit Event | `skos:exactMatch` | `http://hl7.org/fhir/StructureDefinition/AuditEvent` |
| Audit Event | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-xdi5zn4v7qusx3sxuevhn0pz` |
| Audit Agent Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| Audit Agent Reference | `dcterms:source` | `http://hl7.org/fhir/R4/` |
| Audit Agent Reference | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/audit-agent-reference` |
| Audit Agent Reference | `skos:exactMatch` | `http://hl7.org/fhir/R4/auditevent-definitions.html#AuditEvent.agent.who` |
| Audit Agent Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-dkc2ccj5te35z9gd4bu1blcq` |
| Audit Entity Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| Audit Entity Reference | `dcterms:source` | `http://hl7.org/fhir/R4/` |
| Audit Entity Reference | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/audit-entity-reference` |
| Audit Entity Reference | `skos:exactMatch` | `http://hl7.org/fhir/R4/auditevent-definitions.html#AuditEvent.entity.what` |
| Audit Entity Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-gcjyjrnp0wsfoelcp4m05c67` |
| Audit Event Identifier | `dcterms:publisher` | `https://axius-sdc.com` |
| Audit Event Identifier | `dcterms:source` | `http://hl7.org/fhir/R4/` |
| Audit Event Identifier | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/audit-event-identifier` |
| Audit Event Identifier | `skos:exactMatch` | `http://purl.org/dc/terms/identifier` |
| Audit Event Identifier | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-fjhgr5fyqxt2crmg2cb5c513` |
| Data Subject Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| Data Subject Reference | `dcterms:source` | `http://hl7.org/fhir/R4/` |
| Data Subject Reference | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/data-subject-reference` |
| Data Subject Reference | `skos:exactMatch` | `http://hl7.org/fhir/R4/auditevent-definitions.html#AuditEvent.patient` |
| Data Subject Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-sndpbhm3xbd6qtbyxmvh3i0e` |
| On Behalf Of Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| On Behalf Of Reference | `dcterms:source` | `http://hl7.org/fhir/R4/` |
| On Behalf Of Reference | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/on-behalf-of-reference` |
| On Behalf Of Reference | `skos:exactMatch` | `http://hl7.org/fhir/R4/provenance-definitions.html#Provenance.agent.onBehalfOf` |
| On Behalf Of Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-nf1air1zbj8v9w66jozdxmyl` |
| System Identifier | `dcterms:publisher` | `https://axius-sdc.com` |
| System Identifier | `dcterms:source` | `http://hl7.org/fhir/R4/` |
| System Identifier | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/system-identifier` |
| System Identifier | `skos:exactMatch` | `http://hl7.org/fhir/R4/auditevent-definitions.html#AuditEvent.source.observer` |
| System Identifier | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-h3kdbvdtyalpvik97saaf0an` |
| System Location Name | `dcterms:publisher` | `https://axius-sdc.com` |
| System Location Name | `dcterms:source` | `http://hl7.org/fhir/R4/` |
| System Location Name | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/system-location-name` |
| System Location Name | `skos:exactMatch` | `http://hl7.org/fhir/R4/auditevent-definitions.html#AuditEvent.agent.location` |
| System Location Name | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-ujir739mf1g8ajeczs9nzh9m` |
| Audit Event Action | `dcterms:publisher` | `https://axius-sdc.com` |
| Audit Event Action | `dcterms:source` | `http://hl7.org/fhir/R4/` |
| Audit Event Action | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/audit-event-action` |
| Audit Event Action | `skos:exactMatch` | `http://hl7.org/fhir/audit-event-action` |
| Audit Event Action | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-o77vwg7rktjazt7tdxhx7juk` |
| Audit Event Outcome | `dcterms:publisher` | `https://axius-sdc.com` |
| Audit Event Outcome | `dcterms:source` | `http://hl7.org/fhir/R4/` |
| Audit Event Outcome | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/audit-event-outcome` |
| Audit Event Outcome | `skos:exactMatch` | `http://hl7.org/fhir/audit-event-outcome` |
| Audit Event Outcome | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-orfh3fk40nv9ofmsosafgp1v` |
| Confidentiality | `dcterms:publisher` | `https://axius-sdc.com` |
| Confidentiality | `dcterms:source` | `http://terminology.hl7.org/` |
| Confidentiality | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/confidentiality` |
| Confidentiality | `skos:exactMatch` | `http://terminology.hl7.org/CodeSystem/v3-Confidentiality` |
| Confidentiality | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-x5axon2x8uymw61i9npwjry9` |
| Provenance Agent Type | `dcterms:publisher` | `https://axius-sdc.com` |
| Provenance Agent Type | `dcterms:source` | `http://hl7.org/fhir/R4/` |
| Provenance Agent Type | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/provenance-agent-type` |
| Provenance Agent Type | `skos:exactMatch` | `http://terminology.hl7.org/CodeSystem/provenance-participant-type` |
| Provenance Agent Type | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-z8khthbfgqvxxc6jkp6r9mdl` |
| Purpose of Use | `dcterms:publisher` | `https://axius-sdc.com` |
| Purpose of Use | `dcterms:source` | `http://terminology.hl7.org/` |
| Purpose of Use | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/purpose-of-use` |
| Purpose of Use | `skos:exactMatch` | `http://terminology.hl7.org/CodeSystem/v3-ActReason` |
| Purpose of Use | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-q1dmrnj9tdcoxcvjd0348mpr` |
| Audit Recorded At | `dcterms:publisher` | `https://axius-sdc.com` |
| Audit Recorded At | `dcterms:source` | `http://hl7.org/fhir/R4/` |
| Audit Recorded At | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/audit-recorded-at` |
| Audit Recorded At | `skos:exactMatch` | `http://hl7.org/fhir/R4/auditevent-definitions.html#AuditEvent.recorded` |
| Audit Recorded At | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-uwiosm2q9ym3ewr4de910s70` |
| Employment Record | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Record | `dcterms:source` | `https://github.com/Axius-SDC/CordovaOS` |
| Employment Record | `dcterms:identifier` | `https://axius-sdc.com/library/cordova/employment-record` |
| Employment Record | `skos:exactMatch` | `https://schema.org/EmployeeRole` |
| Employment Record | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-h363ljc1j1wn41ozstiq2w4b` |
| Business Registry Number | `rdfs:isDefinedBy` | `http://schema.org/identifier` |
| Business Registry Number | `skos:broadMatch` | `https://schema.org/identifier` |
| Business Registry Number | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-sw5pnp15ao9u4wgxhuwl5psl` |
| National ID (CID) | `rdfs:isDefinedBy` | `http://schema.org/identifier` |
| National ID (CID) | `rdfs:isDefinedBy` | `https://www.wikidata.org/wiki/Q1140371` |
| National ID (CID) | `skos:broadMatch` | `https://schema.org/identifier` |
| National ID (CID) | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-nj7s1gk45tfgyooxpz0qaha3` |
| City | `rdfs:isDefinedBy` | `http://schema.org/City` |
| City | `skos:exactMatch` | `https://schema.org/DefinedTermSet` |
| City | `rdf:type` | `http://www.w3.org/2004/02/skos/core#ConceptScheme` |
| City | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-atdtdfzruh7tya0iv5cz365l` |
| Province | `rdfs:isDefinedBy` | `http://schema.org/AdministrativeArea` |
| Province | `skos:exactMatch` | `https://schema.org/DefinedTermSet` |
| Province | `rdf:type` | `http://www.w3.org/2004/02/skos/core#ConceptScheme` |
| Province | `rdfs:isDefinedBy` | `https://schema.org/State` |
| Province | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-kv5qqs3o4jwcwz9javgw1pzh` |
| Compensation | `dcterms:publisher` | `https://axius-sdc.com` |
| Compensation | `dcterms:source` | `https://github.com/Axius-SDC/CordovaOS` |
| Compensation | `dcterms:identifier` | `https://axius-sdc.com/library/cordova/compensation` |
| Compensation | `skos:closeMatch` | `https://schema.org/ItemList` |
| Compensation | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-bg6dbxwi23er77proxqfduvr` |
| Pay Frequency | `rdfs:isDefinedBy` | `http://release.niem.gov/niem/niem-core/6.0/niem-core.owl#PayPeriodFrequencyCode` |
| Pay Frequency | `skos:exactMatch` | `https://schema.org/DefinedTermSet` |
| Pay Frequency | `rdf:type` | `http://www.w3.org/2004/02/skos/core#ConceptScheme` |
| Pay Frequency | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-ub0fwihnwu5x1pdv68pjwbeu` |
| Salary Amount | `rdfs:isDefinedBy` | `https://schema.org/MonetaryAmount` |
| Salary Amount | `skos:broadMatch` | `http://qudt.org/vocab/quantitykind/Currency` |
| Salary Amount | `rdfs:isDefinedBy` | `https://www.wikidata.org/wiki/Q194489` |
| Salary Amount | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-fhilmnnobgwtisyv26zmwn2g` |
| Employment Association | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Association | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employment-association` |
| Employment Association | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employment Association | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentAssociationType` |
| Employment Association | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-veiing7y1ddaexpvp0pf5wze` |
| Employee Full Time Indicator | `dcterms:publisher` | `https://axius-sdc.com` |
| Employee Full Time Indicator | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employee-full-time-indicator` |
| Employee Full Time Indicator | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employee Full Time Indicator | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmployeeFullTimeIndicator` |
| Employee Pay Hourly Indicator | `dcterms:publisher` | `https://axius-sdc.com` |
| Employee Pay Hourly Indicator | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employee-pay-hourly-indicator` |
| Employee Pay Hourly Indicator | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employee Pay Hourly Indicator | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmployeePayHourlyIndicator` |
| Employee Supervisor Indicator | `dcterms:publisher` | `https://axius-sdc.com` |
| Employee Supervisor Indicator | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employee-supervisor-indicator` |
| Employee Supervisor Indicator | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employee Supervisor Indicator | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmployeeSupervisorIndicator` |
| Employee Contact Information Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| Employee Contact Information Reference | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employee-contact-information-reference` |
| Employee Contact Information Reference | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employee Contact Information Reference | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmployeeContactInformation` |
| Employee Contact Information Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-urzessbeem2kj4z3ld0x6jb1` |
| Employee Identification | `dcterms:publisher` | `https://axius-sdc.com` |
| Employee Identification | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employee-identification` |
| Employee Identification | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employee Identification | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmployeeIdentification` |
| Employee Identification | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-wos7ancvqpdggx6xdtnsjdtu` |
| Employee Occupation | `dcterms:publisher` | `https://axius-sdc.com` |
| Employee Occupation | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employee-occupation` |
| Employee Occupation | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employee Occupation | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmployeeOccupationText` |
| Employee Occupation | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-ns8dekdo3100r8zgj3r5773s` |
| Employee Rank | `dcterms:publisher` | `https://axius-sdc.com` |
| Employee Rank | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employee-rank` |
| Employee Rank | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employee Rank | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmployeeRankText` |
| Employee Rank | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-exwd705vvkcsavizr7yw73r3` |
| Employee Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| Employee Reference | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employee-reference` |
| Employee Reference | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employee Reference | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/Employee` |
| Employee Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-gnv4qotitjshdtauz4osyqp2` |
| Employee Shift | `dcterms:publisher` | `https://axius-sdc.com` |
| Employee Shift | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employee-shift` |
| Employee Shift | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employee Shift | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmployeeShiftText` |
| Employee Shift | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-sqet5e8oriiu8t33x9ayau0q` |
| Employee Supervisor Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| Employee Supervisor Reference | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employee-supervisor-reference` |
| Employee Supervisor Reference | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employee Supervisor Reference | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmployeeSupervisor` |
| Employee Supervisor Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-inh39quee7dorifcfdk4jzlj` |
| Employer Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| Employer Reference | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employer-reference` |
| Employer Reference | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employer Reference | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/Employer` |
| Employer Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-mwgznh9pfu2pbmkfszawmshs` |
| Employment Location Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Location Reference | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employment-location-reference` |
| Employment Location Reference | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employment Location Reference | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentLocation` |
| Employment Location Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-w6o1hh3qtc5kldmmhwey90k8` |
| Employment Status | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Status | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employment-status` |
| Employment Status | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employment Status | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentStatus` |
| Employment Status | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-p40w5sobi97p62lxufv11et7` |
| Employee Hours Daily Quantity | `dcterms:publisher` | `https://axius-sdc.com` |
| Employee Hours Daily Quantity | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employee-hours-daily-quantity` |
| Employee Hours Daily Quantity | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employee Hours Daily Quantity | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmployeeHoursDailyQuantity` |
| Employee Hours Daily Quantity | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-jpm113mhdrjzdx2bai3f0vti` |
| Employee Hours Weekly Quantity | `dcterms:publisher` | `https://axius-sdc.com` |
| Employee Hours Weekly Quantity | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employee-hours-weekly-quantity` |
| Employee Hours Weekly Quantity | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employee Hours Weekly Quantity | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmployeeHoursWeeklyQuantity` |
| Employee Hours Weekly Quantity | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-co8uui29ikepz6dgiie52b85` |
| Employment Pay Rate Amount | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Pay Rate Amount | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employment-pay-rate-amount` |
| Employment Pay Rate Amount | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employment Pay Rate Amount | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentPayRateAmount` |
| Employment Pay Rate Amount | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-j5ww4ctan467cp23kjfytulw` |
| Employment Length Duration | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Length Duration | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employment-length-duration` |
| Employment Length Duration | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employment Length Duration | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentLengthDuration` |
| Employment Length Duration | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-pahkyfowm2ey1opnqpfue3nn` |
| Employment Position | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Position | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employment-position` |
| Employment Position | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employment Position | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentPositionType` |
| Employment Position | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-d64r5cxfhe6w2g6jdelezv6z` |
| Employment Position Essential Indicator | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Position Essential Indicator | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employment-position-essential-indicator` |
| Employment Position Essential Indicator | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employment Position Essential Indicator | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentPositionEssentialIndicator` |
| Employment Position Temporary Indicator | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Position Temporary Indicator | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employment-position-temporary-indicator` |
| Employment Position Temporary Indicator | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employment Position Temporary Indicator | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentPositionTemporaryIndicator` |
| Employment Position Department Name | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Position Department Name | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employment-position-department-name` |
| Employment Position Department Name | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employment Position Department Name | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentPositionDepartmentName` |
| Employment Position Department Name | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-guq9lttvawsetx2hq59htcrq` |
| Employment Position Duty | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Position Duty | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employment-position-duty` |
| Employment Position Duty | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employment Position Duty | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentPositionDutyText` |
| Employment Position Duty | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-joguuevnkhxphbzg6ex5q6ek` |
| Employment Position Identification | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Position Identification | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employment-position-identification` |
| Employment Position Identification | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employment Position Identification | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentPositionIdentification` |
| Employment Position Identification | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-movuf8z9eesyiloglnottkj9` |
| Employment Position Location Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Position Location Reference | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employment-position-location-reference` |
| Employment Position Location Reference | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employment Position Location Reference | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentPositionLocation` |
| Employment Position Location Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-j9vyb9u2lpnk1pwm2v6w9mvf` |
| Employment Position Name | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Position Name | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employment-position-name` |
| Employment Position Name | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employment Position Name | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentPositionName` |
| Employment Position Name | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-ewpg4vc080p0wkl864sjug1l` |
| Employment Position Required Education | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Position Required Education | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employment-position-required-education` |
| Employment Position Required Education | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employment Position Required Education | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentPositionRequiredEducationText` |
| Employment Position Required Education | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-ife3z8wi5zsgy9y6n9p164ey` |
| Employment Position Required Job Skill | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Position Required Job Skill | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employment-position-required-job-skill` |
| Employment Position Required Job Skill | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employment Position Required Job Skill | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentPositionRequiredJobSkillText` |
| Employment Position Required Job Skill | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-egi28a30eh1mkd1beytxukel` |
| Employment Position Basis Code | `dcterms:publisher` | `https://axius-sdc.com` |
| Employment Position Basis Code | `dcterms:identifier` | `https://axius-sdc.com/library/niem/employment-position-basis-code` |
| Employment Position Basis Code | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/niem-core.xsd` |
| Employment Position Basis Code | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentPositionBasisCode` |
| Employment Position Basis Code | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/niem-core/6.0/EmploymentPositionBasisCodeSimpleType` |
| Employment Position Basis Code | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-ky0m82t8trj136gmcyon675o` |
| PROV Activity | `dcterms:publisher` | `https://axius-sdc.com` |
| PROV Activity | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/prov-activity` |
| PROV Activity | `skos:exactMatch` | `http://www.w3.org/ns/prov#Activity` |
| PROV Activity | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| PROV Activity | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-u6vp5b222b9jcd63wovly6rj` |
| Activity Description | `dcterms:publisher` | `https://axius-sdc.com` |
| Activity Description | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/activity-description` |
| Activity Description | `skos:exactMatch` | `http://purl.org/dc/terms/description` |
| Activity Description | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Activity Description | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-hhusuzzig19rs46ngz23k5g7` |
| Activity Identifier | `dcterms:publisher` | `https://axius-sdc.com` |
| Activity Identifier | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/activity-identifier` |
| Activity Identifier | `skos:exactMatch` | `http://purl.org/dc/terms/identifier` |
| Activity Identifier | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Activity Identifier | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-wr06h54xqqw2q9id8i9673jy` |
| Activity Label | `dcterms:publisher` | `https://axius-sdc.com` |
| Activity Label | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/activity-label` |
| Activity Label | `skos:exactMatch` | `http://www.w3.org/2000/01/rdf-schema#label` |
| Activity Label | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Activity Label | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-r6hkunjm2q0hlxiknlc9ljix` |
| Activity Location | `dcterms:publisher` | `https://axius-sdc.com` |
| Activity Location | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/activity-location` |
| Activity Location | `skos:exactMatch` | `http://www.w3.org/ns/prov#atLocation` |
| Activity Location | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Activity Location | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-uzai5uey5p1fnn9ezj9u6vor` |
| Activity Type | `dcterms:publisher` | `https://axius-sdc.com` |
| Activity Type | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/activity-type` |
| Activity Type | `skos:exactMatch` | `http://www.w3.org/ns/prov#type` |
| Activity Type | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Activity Type | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-jjzmhdxvbt97pq81iwqubtxk` |
| Error Message | `dcterms:publisher` | `https://axius-sdc.com` |
| Error Message | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/error-message` |
| Error Message | `dcterms:source` | `https://schema.org/` |
| Error Message | `skos:exactMatch` | `https://schema.org/error` |
| Error Message | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-xlgjqdpwdbn2re3mdh5yy2rk` |
| Had Plan Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| Had Plan Reference | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/had-plan-reference` |
| Had Plan Reference | `skos:exactMatch` | `http://www.w3.org/ns/prov#hadPlan` |
| Had Plan Reference | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Had Plan Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-vhezo2cckpe92x4c3j2memeh` |
| Used Entity Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| Used Entity Reference | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/used-entity-reference` |
| Used Entity Reference | `skos:exactMatch` | `http://www.w3.org/ns/prov#used` |
| Used Entity Reference | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Used Entity Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-t0whhrqtnb54te4mk48i1ooj` |
| Was Associated With Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| Was Associated With Reference | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/was-associated-with-reference` |
| Was Associated With Reference | `skos:exactMatch` | `http://www.w3.org/ns/prov#wasAssociatedWith` |
| Was Associated With Reference | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Was Associated With Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-r48alj7hc3797qfjnf2uj71n` |
| Was Ended By Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| Was Ended By Reference | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/was-ended-by-reference` |
| Was Ended By Reference | `skos:exactMatch` | `http://www.w3.org/ns/prov#wasEndedBy` |
| Was Ended By Reference | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Was Ended By Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-ueb5g1ojzlwwt0mnds5zb6wl` |
| Was Informed By Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| Was Informed By Reference | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/was-informed-by-reference` |
| Was Informed By Reference | `skos:exactMatch` | `http://www.w3.org/ns/prov#wasInformedBy` |
| Was Informed By Reference | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Was Informed By Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-qh84jdzp1kxt85aq4ilo0svk` |
| Was Started By Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| Was Started By Reference | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/was-started-by-reference` |
| Was Started By Reference | `skos:exactMatch` | `http://www.w3.org/ns/prov#wasStartedBy` |
| Was Started By Reference | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Was Started By Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-ginfqbk7q59ld2r4us8sjnv1` |
| Activity Status | `dcterms:publisher` | `https://axius-sdc.com` |
| Activity Status | `dcterms:source` | `https://w3id.org/dpv` |
| Activity Status | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/activity-status` |
| Activity Status | `skos:closeMatch` | `https://w3id.org/dpv#ActivityStatus` |
| Activity Status | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-lt8gq0d1x5bdff7zrs7zz4ew` |
| Ended At | `dcterms:publisher` | `https://axius-sdc.com` |
| Ended At | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/ended-at-time` |
| Ended At | `skos:exactMatch` | `http://www.w3.org/ns/prov#endedAtTime` |
| Ended At | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Ended At | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-a5scyosu6j84vz350mqyrzl2` |
| Started At | `dcterms:publisher` | `https://axius-sdc.com` |
| Started At | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/started-at-time` |
| Started At | `skos:exactMatch` | `http://www.w3.org/ns/prov#startedAtTime` |
| Started At | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Started At | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-sa4nl1kbpdr842fkucvfjkpq` |
| PROV Agent | `dcterms:publisher` | `https://axius-sdc.com` |
| PROV Agent | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/prov-agent` |
| PROV Agent | `skos:exactMatch` | `http://www.w3.org/ns/prov#Agent` |
| PROV Agent | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| PROV Agent | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-s7h1g0a5mndprwfk38ypflwu` |
| Acted On Behalf Of Reference | `dcterms:publisher` | `https://axius-sdc.com` |
| Acted On Behalf Of Reference | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/acted-on-behalf-of-reference` |
| Acted On Behalf Of Reference | `skos:exactMatch` | `http://www.w3.org/ns/prov#actedOnBehalfOf` |
| Acted On Behalf Of Reference | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Acted On Behalf Of Reference | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-og08xf6bu928uuz6t3y0e23f` |
| Agent Description | `dcterms:publisher` | `https://axius-sdc.com` |
| Agent Description | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/agent-description` |
| Agent Description | `skos:exactMatch` | `http://purl.org/dc/terms/description` |
| Agent Description | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Agent Description | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-gb78cmuyo72hqs5apymdki7l` |
| Agent Email | `dcterms:publisher` | `https://axius-sdc.com` |
| Agent Email | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/agent-email` |
| Agent Email | `skos:exactMatch` | `http://xmlns.com/foaf/0.1/mbox` |
| Agent Email | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Agent Email | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-qb90a0sp9vvb6c5cbcf236ys` |
| Agent Identifier | `dcterms:publisher` | `https://axius-sdc.com` |
| Agent Identifier | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/agent-identifier` |
| Agent Identifier | `skos:exactMatch` | `http://purl.org/dc/terms/identifier` |
| Agent Identifier | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Agent Identifier | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-w2ruemcfy35rw60jl1t9dew2` |
| Agent Name | `dcterms:publisher` | `https://axius-sdc.com` |
| Agent Name | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/agent-name` |
| Agent Name | `skos:exactMatch` | `http://xmlns.com/foaf/0.1/name` |
| Agent Name | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| Agent Name | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-xxe21o9ojzmy9wxxky1tnmog` |
| Agent Organization Name | `dcterms:publisher` | `https://axius-sdc.com` |
| Agent Organization Name | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/agent-organization-name` |
| Agent Organization Name | `dcterms:source` | `https://schema.org/` |
| Agent Organization Name | `skos:exactMatch` | `https://schema.org/legalName` |
| Agent Organization Name | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-eftvwi5byq6cdtd931qyxzw0` |
| Software Name | `dcterms:publisher` | `https://axius-sdc.com` |
| Software Name | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/software-name` |
| Software Name | `dcterms:source` | `https://schema.org/` |
| Software Name | `skos:exactMatch` | `https://schema.org/SoftwareApplication` |
| Software Name | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-aa663ivutjf2fs4757t0bbzy` |
| Software Version | `dcterms:publisher` | `https://axius-sdc.com` |
| Software Version | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/software-version` |
| Software Version | `dcterms:source` | `https://schema.org/` |
| Software Version | `skos:exactMatch` | `https://schema.org/softwareVersion` |
| Software Version | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-x0lebwtobgaelj5pev3258sd` |
| PROV Agent Type | `dcterms:publisher` | `https://axius-sdc.com` |
| PROV Agent Type | `dcterms:identifier` | `https://axius-sdc.com/library/provgov/prov-agent-type` |
| PROV Agent Type | `skos:exactMatch` | `http://www.w3.org/ns/prov#Agent` |
| PROV Agent Type | `dcterms:source` | `https://www.w3.org/TR/prov-o/` |
| PROV Agent Type | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-qnu4571wlhiqe1w451vjqix2` |

## Using This Model with AI Assistants

### Quick Start Prompt

Copy and customize this prompt for your AI assistant:

```
I have an SDC4-compliant data model called "Employment Record 4.6.2" and need help
creating a data entry application.

**Attached Files:**
- XML Schema (dm-ihhsx94h36cs2q0xjq7jvdzy.xsd)
- Example instance (dm-ihhsx94h36cs2q0xjq7jvdzy.xml)
- HTML documentation (dm-ihhsx94h36cs2q0xjq7jvdzy.html)

**What I Need:**
I need a [specify framework: Python Reflex / React / Django / etc.] application that:

1. **Data Import**: Import data from CSV files
2. **Data Storage**: Store in [SQLite / PostgreSQL / MySQL / etc.] database
3. **Data Entry**: Forms for creating/editing records with validation
4. **Data Browser**: View, filter, and search records
5. **Export**: Export data back to CSV or XML

**Database Design:**
Each SDC4 Cluster in the schema should map to a database table with
appropriate relationships.

**My Specific Requirements:**
[Add your specific needs here]

Please analyze the schema and propose an application architecture.
```

### Example Use Cases

**Python Reflex Data Entry App:**
```
Create a Python Reflex application for data entry based on the
"Employment Record 4.6.2" SDC4 schema (dm-ihhsx94h36cs2q0xjq7jvdzy.xsd).
Include CSV import, SQLite storage, forms with validation, and a data browser.
Use the sdcvalidator library for full SDC4 XML validation.
```

**React/Next.js Web App:**
```
Build a React/Next.js application with a REST API backend for the
"Employment Record 4.6.2" schema (dm-ihhsx94h36cs2q0xjq7jvdzy.xsd).
Frontend: data entry forms and browser using the schema structure.
Backend: Node.js/Express with PostgreSQL for storage.
```

**Django Admin Interface:**
```
Generate Django models from the "Employment Record 4.6.2" SDC4 schema (dm-ihhsx94h36cs2q0xjq7jvdzy.xsd)
with a custom admin interface.
Each cluster should be a Django model with appropriate field types.
Include CSV import/export via Django admin actions.
```

**REST API Only:**
```
Create a FastAPI REST API for the "Employment Record 4.6.2" data model (dm-ihhsx94h36cs2q0xjq7jvdzy.xsd).
Endpoints for CRUD operations on each cluster.
Include XML validation using sdcvalidator.
Return both JSON and XML responses.
```

## SDC4 Validation (Optional but Recommended)

For full SDC4 compliance with XML validation, use the `sdcvalidator` Python library.

### Installation

```bash
pip install sdcvalidator
```

### Basic Usage

```python
from sdcvalidator import SDC4Validator

# Initialize validator with your SDC4 data model schema
validator = SDC4Validator('dm-ihhsx94h36cs2q0xjq7jvdzy.xsd')

# Validate and get a detailed report
report = validator.validate_and_report('data.xml')

if report['valid']:
    print('Valid SDC4 XML instance')
else:
    print('Validation errors:')
    for error in report['errors']:
        print(f"  - {error['xpath']}: {error['reason']}")
```

### ExceptionalValue Recovery

When validation errors occur, sdcvalidator can quarantine invalid data
with ISO 21090 ExceptionalValue elements:

```python
validator = SDC4Validator('dm-ihhsx94h36cs2q0xjq7jvdzy.xsd')
recovered_tree = validator.validate_with_recovery('data.xml')
validator.save_recovered_xml('recovered_data.xml', 'data.xml')
```

**Note**: XML validation is completely optional. You can build applications
using only JSON, implement custom validation, or add sdcvalidator later.

## GQL Graph Database Usage

The `dm-ihhsx94h36cs2q0xjq7jvdzy.gql` file contains GQL CREATE statements for property
graph databases (e.g., Neo4j, Amazon Neptune, TigerGraph).

### Loading into Neo4j

```cypher
// Load the GQL file content
// Copy the CREATE statements from dm-ihhsx94h36cs2q0xjq7jvdzy.gql into the Neo4j browser
```

### Example Queries

```cypher
// Find all components in this data model
MATCH (n:ModelComponent) RETURN n.label, n.sdcType

// Show the structural hierarchy
MATCH (dm:DataModel)-[:HAS_ROOT_CLUSTER]->(c:Cluster)-[:CONTAINS_COMPONENT]->(comp)
RETURN dm.label, c.label, comp.label, comp.sdcType

// Find components with specific constraints
MATCH (n:ModelComponent) WHERE n.minLength IS NOT NULL
RETURN n.label, n.minLength, n.maxLength
```

## Tips for Working with AI Assistants

### 1. Start with Architecture Discussion

Before asking for code, ask the AI to:
- Analyze the schema structure
- Identify complex relationships
- Recommend database design
- Suggest appropriate frameworks

### 2. Iterate in Phases

- **Phase 1**: Basic data models and storage
- **Phase 2**: Data entry forms
- **Phase 3**: Data browser and search
- **Phase 4**: CSV import/export
- **Phase 5**: Advanced features (auth, reporting, etc.)

### 3. Leverage the Documentation

The `dm-ihhsx94h36cs2q0xjq7jvdzy.html` file contains human-readable descriptions,
constraint definitions, business rules, and semantic links.
Share this with the AI for better understanding.

### 4. Database Schema Mapping

**Option 1: Normalized Tables (Traditional)**
```
Cluster -> Database Table
Sub-Cluster -> Separate Table with Foreign Key
Component -> Table Column
```

**Option 2: JSON Embedding (Simpler)**
```
Main Cluster -> Table
Sub-Clusters -> JSON Column
Components -> Mixed (simple types as columns, complex as JSON)
```

Ask your AI assistant which approach fits your use case.

## Additional Resources

**SDC4 Specification:**
- [Semantic Data Charter](https://semanticdatacharter.org)

**sdcvalidator Documentation:**
- [PyPI Package](https://pypi.org/project/sdcvalidator/)

**Framework Documentation:**
- [Python Reflex](https://reflex.dev)
- [Django](https://www.djangoproject.com)
- [React](https://react.dev)
- [FastAPI](https://fastapi.tiangolo.com)

---

**Generated by SDCStudio** -- Your SDC4-compliant data modeling platform
