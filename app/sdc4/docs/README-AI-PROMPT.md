# Civil Registry 4.6.2

**Model ID**: `dm-m08y9e1rl63z28su94pe7g5j`
**Project**: Cordova
**Description**: Maintain the authoritative identity record for every person in Cordova.

### Dublin Core Metadata
- **Subject**: Civil Registry
- **Language**: en-US
- **Rights**: CC-BY http://creativecommons.org/licenses/by/3.0/
- **Coverage**: Universal
- **Publisher**: Axius SDC, Inc.

## Package Contents

The XML and JSON files are one Governed Data Record in two serializations: one record of data,
validated against this published model, carrying its own definitions, provenance and governance.

- `dm-m08y9e1rl63z28su94pe7g5j.xsd` -- XML Schema Definition (data model structure)
- `dm-m08y9e1rl63z28su94pe7g5j.xml` -- XML instance example with sample data
- `dm-m08y9e1rl63z28su94pe7g5j-instance.json` -- JSON instance example (same structure as XML)
- `dm-m08y9e1rl63z28su94pe7g5j.jsonld` -- JSON-LD semantic schema description
- `dm-m08y9e1rl63z28su94pe7g5j.html` -- Human-readable model documentation
- `dm-m08y9e1rl63z28su94pe7g5j_shacl.ttl` -- SHACL shapes for validating record RDF
- `dm-m08y9e1rl63z28su94pe7g5j.ttl` -- RDF triples extracted from XSD (Turtle format)
- `dm-m08y9e1rl63z28su94pe7g5j.rdf` -- RDF triples extracted from XSD (RDF/XML format)
- `dm-m08y9e1rl63z28su94pe7g5j.gql` -- GQL CREATE statements for property graph databases
- `SHACL_README.md` -- SHACL usage guide
- `README-AI-PROMPT.md` -- This file

## XML Template Placeholders

The XML instance file (`dm-m08y9e1rl63z28su94pe7g5j.xml`) is a **maximal template** containing every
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
| **Civil Registry Governed Record** | Cluster | `arrre64w5x6l0j7051qdqkms` | 1 components; 4 sub-cluster(s) |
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
|   **Civil Registry Record** | Cluster | `t5gmps5ooew0ugwqax8ee5xd` | 3 components; 4 sub-cluster(s) |
|     National ID (CID) | XdString | `fqp0tz4huaky1x4ube9aqoij` | exactLen=16; pattern=`COR-(AL|BR|CE)0[1-3]-[0-9]{6}` |
|     Person Gender Identity Code | XdToken | `aovzdjz4u6fs5ok9nfy7yb8j` | 9 enum(s) |
|     Marital Status | XdToken | `d28q7ibds50v0n49g4xderzg` | 11 enum(s) |
|     **Address (Cordova)** | Cluster | `wrbyljeimvnd8v4th3x1dqha` | 5 components |
|       Address (Line 1) | XdString | `uolciu8znbc6w3uztej9q5za` | maxLen=200 |
|       Address (Line 2) | XdString | `f9pfpmznybrhl1qpjpevzuw1` | maxLen=200 |
|       Postal Code | XdString | `w6nfslk6scfpenoewq3eqnev` | maxLen=15 |
|       City | XdToken | `hwhzdmk0gg8aytjiisot0aml` | 9 enum(s) |
|       Province | XdToken | `zbtauckr6lu51mrs65dw0t0u` | 3 enum(s) |
|     **Contact Point** | Cluster | `lnmra5y0i2qg7siasl8rvzt9` | 6 components |
|       Website URL | XdLink | `wriny2gz8aqcvffmfpwbompk` | -- |
|       Email Address | XdString | `m3kg45siwbvy5vo386zxlm1i` | maxLen=254; pattern=`.+@.+\..+` |
|       Fax Number | XdString | `ol546gr9m1zb9gs7u1axsxy2` | maxLen=20; pattern=`\+?\d[\d\s\-\(\)]{6,18}` |
|       Phone Number | XdString | `z7rbrf0sayajokcyts6hgn77` | maxLen=20; pattern=`\+?\d[\d\s\-\(\)]{6,18}` |
|       Contact Method | XdToken | `a8lkiam07p9y7aq79d48zppy` | 7 enum(s) |
|       Contact Use | XdToken | `twcdi0k0h8lv6kr129fnuaef` | 5 enum(s) |
|     **Family Relationship** | Cluster | `ju3teo75bhxu0x12fcvrti18` | 2 components; 1 sub-cluster(s) |
|       National ID (CID) | XdString | `fqp0tz4huaky1x4ube9aqoij` | exactLen=16; pattern=`COR-(AL|BR|CE)0[1-3]-[0-9]{6}` |
|       Relationship to Subject | XdToken | `wrtkdmpuyrccppnxvao67wpi` | 18 enum(s) |
|       **Date Range** | Cluster | `nxiuv7e6yfeqkjnn1jo4aagb` | 2 components |
|         Date Range End | XdTemporal | `itmu8xin6e1vxch30756p01u` | -- |
|         Date Range Start | XdTemporal | `pcon2g4gfrv41d8j2qu0p1mj` | -- |
|     **Person (Demographics)** | Cluster | `rn3454xkvlskvci1c3n4ym7y` | 4 components; 1 sub-cluster(s) |
|       Administrative Gender | XdToken | `wntfb7n5q8d2p2hqaq13zqcn` | 4 enum(s) |
|       Country Code ISO 3166 | XdToken | `e01744ffdb0mzz9m7uubhshu` | 249 enum(s) |
|       Language Code | XdToken | `gga6bpkisi6x7luu1wwiygz7` | 184 enum(s) |
|       Date of Birth | XdTemporal | `r4mbb5xawenvjobtz3f7fh09` | -- |
|       **Full Name (Person)** | Cluster | `sa16c32mdfsddza8tdp1cgza` | 6 components |
|         Given Name (Person) | XdString | `vp4kqty0pkvoq74zmms5off6` | minLen=1; maxLen=100 |
|         Middle Name (Person) | XdString | `ls6agzlezyz259d70j9yu4ht` | minLen=1; maxLen=100 |
|         Name Prefix | XdString | `y6gmu1he2x39q1vcaqml0w55` | maxLen=20 |
|         Name Suffix | XdString | `xqydb4thjw74jjn01wwh75nw` | maxLen=20 |
|         Surname (Person) | XdString | `snis7881x2bvdkfcjtjsqllf` | minLen=1; maxLen=100 |
|         Name Use | XdToken | `vg2qmdx4javebsfjmkgp1csm` | 7 enum(s) |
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
DM: Civil Registry 4.6.2
  [Cluster] Civil Registry Governed Record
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
    [Cluster] Civil Registry Record
      [XdString] National ID (CID)
      [XdToken] Person Gender Identity Code
      [XdToken] Marital Status
      [Cluster] Address (Cordova)
        [XdString] Address (Line 1)
        [XdString] Address (Line 2)
        [XdString] Postal Code
        [XdToken] City
        [XdToken] Province
      [Cluster] Contact Point
        [XdLink] Website URL
        [XdString] Email Address
        [XdString] Fax Number
        [XdString] Phone Number
        [XdToken] Contact Method
        [XdToken] Contact Use
      [Cluster] Family Relationship
        [XdString] National ID (CID)
        [XdToken] Relationship to Subject
        [Cluster] Date Range
          [XdTemporal] Date Range End
          [XdTemporal] Date Range Start
      [Cluster] Person (Demographics)
        [XdToken] Administrative Gender
        [XdToken] Country Code ISO 3166
        [XdToken] Language Code
        [XdTemporal] Date of Birth
        [Cluster] Full Name (Person)
          [XdString] Given Name (Person)
          [XdString] Middle Name (Person)
          [XdString] Name Prefix
          [XdString] Name Suffix
          [XdString] Surname (Person)
          [XdToken] Name Use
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
| Civil Registry Governed Record | `dcterms:publisher` | `https://axius-sdc.com` |
| Civil Registry Governed Record | `dcterms:source` | `https://github.com/Axius-SDC/CordovaOS` |
| Civil Registry Governed Record | `dcterms:identifier` | `https://axius-sdc.com/library/cordova/civil-registry-governed-record` |
| Civil Registry Governed Record | `skos:exactMatch` | `http://www.w3.org/ns/prov#Entity` |
| Civil Registry Governed Record | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-j3kqztp8i4lnexmdcqpqaq4d` |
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
| Civil Registry Record | `dcterms:publisher` | `https://axius-sdc.com` |
| Civil Registry Record | `dcterms:source` | `https://github.com/Axius-SDC/CordovaOS` |
| Civil Registry Record | `dcterms:identifier` | `https://axius-sdc.com/library/cordova/civil-registry-record` |
| Civil Registry Record | `skos:exactMatch` | `https://schema.org/Person` |
| Civil Registry Record | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-zwpg88z524e0lfts495frw06` |
| National ID (CID) | `rdfs:isDefinedBy` | `http://schema.org/identifier` |
| National ID (CID) | `rdfs:isDefinedBy` | `https://www.wikidata.org/wiki/Q1140371` |
| National ID (CID) | `skos:broadMatch` | `https://schema.org/identifier` |
| National ID (CID) | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-nj7s1gk45tfgyooxpz0qaha3` |
| Person Gender Identity Code | `dcterms:publisher` | `https://axius-sdc.com` |
| Person Gender Identity Code | `dcterms:identifier` | `https://axius-sdc.com/library/niem/hs-person-gender-identity-code` |
| Person Gender Identity Code | `dcterms:source` | `https://docs.oasis-open.org/niemopen/niem-model/v6.0/ps02/xsd/domains/hs.xsd` |
| Person Gender Identity Code | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/domains/humanServices/6.0/PersonGenderIdentityCode` |
| Person Gender Identity Code | `skos:exactMatch` | `https://docs.oasis-open.org/niemopen/ns/model/domains/humanServices/6.0/PersonGenderIdentityCodeSimpleType` |
| Person Gender Identity Code | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-zpl6u6qj9mbjvxartbaed049` |
| Marital Status | `dcterms:publisher` | `https://axius-sdc.com` |
| Marital Status | `dcterms:source` | `http://terminology.hl7.org/` |
| Marital Status | `dcterms:identifier` | `https://axius-sdc.com/library/default/marital-status` |
| Marital Status | `skos:closeMatch` | `http://purl.obolibrary.org/obo/NCIT_C25188` |
| Marital Status | `skos:exactMatch` | `http://terminology.hl7.org/CodeSystem/v3-MaritalStatus` |
| Marital Status | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-kno6n8p7tg46oozbqkm1u3zk` |
| Address (Cordova) | `dcterms:publisher` | `https://axius-sdc.com` |
| Address (Cordova) | `dcterms:source` | `https://github.com/Axius-SDC/CordovaOS` |
| Address (Cordova) | `dcterms:identifier` | `https://axius-sdc.com/library/cordova/cordova-address` |
| Address (Cordova) | `skos:exactMatch` | `https://schema.org/PostalAddress` |
| Address (Cordova) | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-hsy6giqwj6g3eeh7ahp44j6h` |
| Address (Line 1) | `dcterms:publisher` | `https://axius-sdc.com` |
| Address (Line 1) | `dcterms:identifier` | `https://axius-sdc.com/library/default/address-line-1` |
| Address (Line 1) | `dcterms:source` | `https://schema.org/` |
| Address (Line 1) | `skos:exactMatch` | `https://schema.org/streetAddress` |
| Address (Line 1) | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-ncxxt7wgs7soxw7kbmapxvg3` |
| Address (Line 2) | `dcterms:publisher` | `https://axius-sdc.com` |
| Address (Line 2) | `dcterms:identifier` | `https://axius-sdc.com/library/default/address-line-2` |
| Address (Line 2) | `dcterms:source` | `https://schema.org/` |
| Address (Line 2) | `skos:exactMatch` | `https://schema.org/streetAddress` |
| Address (Line 2) | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-sexw93x5276zwsn1qx15htpv` |
| Postal Code | `dcterms:publisher` | `https://axius-sdc.com` |
| Postal Code | `dcterms:identifier` | `https://axius-sdc.com/library/default/postal-code` |
| Postal Code | `dcterms:source` | `https://schema.org/` |
| Postal Code | `skos:exactMatch` | `https://def.isotc211.org/codeset/AddressComponentType/postcode` |
| Postal Code | `skos:exactMatch` | `https://schema.org/postalCode` |
| Postal Code | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-gf841eedvv6cjiegs934srai` |
| City | `rdfs:isDefinedBy` | `http://schema.org/City` |
| City | `skos:exactMatch` | `https://schema.org/DefinedTermSet` |
| City | `rdf:type` | `http://www.w3.org/2004/02/skos/core#ConceptScheme` |
| City | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-atdtdfzruh7tya0iv5cz365l` |
| Province | `rdfs:isDefinedBy` | `http://schema.org/AdministrativeArea` |
| Province | `skos:exactMatch` | `https://schema.org/DefinedTermSet` |
| Province | `rdf:type` | `http://www.w3.org/2004/02/skos/core#ConceptScheme` |
| Province | `rdfs:isDefinedBy` | `https://schema.org/State` |
| Province | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-kv5qqs3o4jwcwz9javgw1pzh` |
| Contact Point | `dcterms:publisher` | `https://axius-sdc.com` |
| Contact Point | `dcterms:identifier` | `https://axius-sdc.com/library/default/contact-point` |
| Contact Point | `dcterms:source` | `https://schema.org/` |
| Contact Point | `skos:exactMatch` | `https://schema.org/ContactPoint` |
| Contact Point | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-lsgw31cvaf6fahhpjjkp8jgf` |
| Website URL | `dcterms:publisher` | `https://axius-sdc.com` |
| Website URL | `dcterms:identifier` | `https://axius-sdc.com/library/default/website-url` |
| Website URL | `dcterms:source` | `https://schema.org/` |
| Website URL | `skos:exactMatch` | `https://schema.org/url` |
| Website URL | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-t4fl1c1qbhmgyem3fczjdq16` |
| Email Address | `dcterms:publisher` | `https://axius-sdc.com` |
| Email Address | `dcterms:identifier` | `https://axius-sdc.com/library/default/email-address` |
| Email Address | `dcterms:source` | `https://www.rfc-editor.org/rfc/rfc5321` |
| Email Address | `skos:exactMatch` | `https://schema.org/email` |
| Email Address | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-q922mqaon3yn5zlwf2bszf28` |
| Fax Number | `dcterms:publisher` | `https://axius-sdc.com` |
| Fax Number | `dcterms:source` | `https://www.itu.int/rec/T-REC-E.164` |
| Fax Number | `dcterms:identifier` | `https://axius-sdc.com/library/default/fax-number` |
| Fax Number | `skos:exactMatch` | `https://schema.org/faxNumber` |
| Fax Number | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-ll6ltsnvakomixuitxkbkxfz` |
| Phone Number | `dcterms:publisher` | `https://axius-sdc.com` |
| Phone Number | `dcterms:source` | `https://www.itu.int/rec/T-REC-E.164` |
| Phone Number | `dcterms:identifier` | `https://axius-sdc.com/library/default/phone-number` |
| Phone Number | `skos:exactMatch` | `https://schema.org/telephone` |
| Phone Number | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-zpfwg52r88j6jdypj7rg71ke` |
| Contact Method | `dcterms:publisher` | `https://axius-sdc.com` |
| Contact Method | `dcterms:source` | `http://hl7.org/fhir/R4/` |
| Contact Method | `dcterms:identifier` | `https://axius-sdc.com/library/default/contact-method` |
| Contact Method | `skos:exactMatch` | `http://hl7.org/fhir/contact-point-system` |
| Contact Method | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-d7odwio85w8qjmmqv47hlwqf` |
| Contact Use | `dcterms:publisher` | `https://axius-sdc.com` |
| Contact Use | `dcterms:source` | `http://hl7.org/fhir/R4/` |
| Contact Use | `dcterms:identifier` | `https://axius-sdc.com/library/default/contact-use` |
| Contact Use | `skos:exactMatch` | `http://hl7.org/fhir/contact-point-use` |
| Contact Use | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-agwchlzmo8jdqns215uq2can` |
| Family Relationship | `dcterms:publisher` | `https://axius-sdc.com` |
| Family Relationship | `dcterms:source` | `https://github.com/Axius-SDC/CordovaOS` |
| Family Relationship | `dcterms:identifier` | `https://axius-sdc.com/library/cordova/family-relationship` |
| Family Relationship | `skos:exactMatch` | `https://schema.org/relatedTo` |
| Family Relationship | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-wn4ljk3wb65gn55jy7lnce4b` |
| National ID (CID) | `rdfs:isDefinedBy` | `http://schema.org/identifier` |
| National ID (CID) | `rdfs:isDefinedBy` | `https://www.wikidata.org/wiki/Q1140371` |
| National ID (CID) | `skos:broadMatch` | `https://schema.org/identifier` |
| National ID (CID) | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-nj7s1gk45tfgyooxpz0qaha3` |
| Relationship to Subject | `dcterms:publisher` | `https://axius-sdc.com` |
| Relationship to Subject | `dcterms:source` | `http://terminology.hl7.org/` |
| Relationship to Subject | `dcterms:identifier` | `https://axius-sdc.com/library/default/relationship-to-subject` |
| Relationship to Subject | `skos:closeMatch` | `http://hl7.org/fhir/ValueSet/relatedperson-relationshiptype` |
| Relationship to Subject | `skos:exactMatch` | `http://terminology.hl7.org/CodeSystem/v3-RoleCode` |
| Relationship to Subject | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-m311ypqz7cdyxi405xbawk10` |
| Date Range | `dcterms:publisher` | `https://axius-sdc.com` |
| Date Range | `dcterms:identifier` | `https://axius-sdc.com/library/default/date-range` |
| Date Range | `dcterms:source` | `https://schema.org/` |
| Date Range | `skos:closeMatch` | `http://www.wikidata.org/entity/Q186081` |
| Date Range | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-ru9u47yxhe337pslpxm6cflx` |
| Date Range End | `dcterms:publisher` | `https://axius-sdc.com` |
| Date Range End | `dcterms:identifier` | `https://axius-sdc.com/library/default/date-range-end` |
| Date Range End | `dcterms:source` | `https://schema.org/` |
| Date Range End | `skos:exactMatch` | `https://schema.org/endDate` |
| Date Range End | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-moo2lije2b05ylq8q4t52lcb` |
| Date Range Start | `dcterms:publisher` | `https://axius-sdc.com` |
| Date Range Start | `dcterms:identifier` | `https://axius-sdc.com/library/default/date-range-start` |
| Date Range Start | `dcterms:source` | `https://schema.org/` |
| Date Range Start | `skos:exactMatch` | `https://schema.org/startDate` |
| Date Range Start | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-bcyjfdwobh9q60umle1amw0w` |
| Person (Demographics) | `dcterms:publisher` | `https://axius-sdc.com` |
| Person (Demographics) | `dcterms:identifier` | `https://axius-sdc.com/library/default/person-demographics` |
| Person (Demographics) | `dcterms:source` | `https://schema.org/` |
| Person (Demographics) | `skos:exactMatch` | `https://schema.org/Person` |
| Person (Demographics) | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-xi4dmklt25j27jfqlno580wk` |
| Administrative Gender | `dcterms:publisher` | `https://axius-sdc.com` |
| Administrative Gender | `dcterms:source` | `http://hl7.org/fhir/R4/` |
| Administrative Gender | `dcterms:identifier` | `https://axius-sdc.com/library/default/administrative-gender` |
| Administrative Gender | `skos:exactMatch` | `http://hl7.org/fhir/administrative-gender` |
| Administrative Gender | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-z9rwcfn0e4esjq6nx1m50rh1` |
| Country Code ISO 3166 | `dcterms:publisher` | `https://axius-sdc.com` |
| Country Code ISO 3166 | `dcterms:source` | `https://www.iso.org/iso-3166-country-codes.html` |
| Country Code ISO 3166 | `dcterms:identifier` | `https://axius-sdc.com/library/default/country-code-iso-3166` |
| Country Code ISO 3166 | `skos:exactMatch` | `http://purl.obolibrary.org/obo/NCIT_C20108` |
| Country Code ISO 3166 | `skos:exactMatch` | `https://schema.org/addressCountry` |
| Country Code ISO 3166 | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-ebi15sjp9r9dqy5we7x9ab5t` |
| Language Code | `dcterms:publisher` | `https://axius-sdc.com` |
| Language Code | `dcterms:source` | `https://www.iso.org/iso-639-language-code` |
| Language Code | `dcterms:identifier` | `https://axius-sdc.com/library/default/language-code` |
| Language Code | `skos:exactMatch` | `http://purl.obolibrary.org/obo/NCIT_C16779` |
| Language Code | `skos:exactMatch` | `https://schema.org/inLanguage` |
| Language Code | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-fbe3w5tmobd1xjin07zmieko` |
| Date of Birth | `dcterms:publisher` | `https://axius-sdc.com` |
| Date of Birth | `dcterms:identifier` | `https://axius-sdc.com/library/default/date-of-birth` |
| Date of Birth | `dcterms:source` | `https://schema.org/` |
| Date of Birth | `skos:exactMatch` | `http://purl.obolibrary.org/obo/NCIT_C68615` |
| Date of Birth | `skos:exactMatch` | `https://schema.org/birthDate` |
| Date of Birth | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-js564tazefb6udqlh12rj04l` |
| Full Name (Person) | `dcterms:publisher` | `https://axius-sdc.com` |
| Full Name (Person) | `dcterms:identifier` | `https://axius-sdc.com/library/default/full-name-person` |
| Full Name (Person) | `dcterms:source` | `https://schema.org/` |
| Full Name (Person) | `skos:closeMatch` | `http://www.wikidata.org/entity/Q1071027` |
| Full Name (Person) | `skos:exactMatch` | `https://schema.org/Person` |
| Full Name (Person) | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-zg5ivimazcfmkqq0ihwd8u08` |
| Given Name (Person) | `dcterms:publisher` | `https://axius-sdc.com` |
| Given Name (Person) | `dcterms:identifier` | `https://axius-sdc.com/library/default/given-name-person` |
| Given Name (Person) | `dcterms:source` | `https://schema.org/` |
| Given Name (Person) | `skos:closeMatch` | `http://www.wikidata.org/entity/Q202444` |
| Given Name (Person) | `skos:exactMatch` | `https://schema.org/givenName` |
| Given Name (Person) | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-l9l169co9r23e6fftpvdz4e3` |
| Middle Name (Person) | `dcterms:publisher` | `https://axius-sdc.com` |
| Middle Name (Person) | `dcterms:identifier` | `https://axius-sdc.com/library/default/middle-name-person` |
| Middle Name (Person) | `dcterms:source` | `https://schema.org/` |
| Middle Name (Person) | `skos:closeMatch` | `http://www.wikidata.org/entity/Q245025` |
| Middle Name (Person) | `skos:exactMatch` | `https://schema.org/additionalName` |
| Middle Name (Person) | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-zcf4f5kjjo497jeb9vtt9rmr` |
| Name Prefix | `dcterms:publisher` | `https://axius-sdc.com` |
| Name Prefix | `dcterms:identifier` | `https://axius-sdc.com/library/default/name-prefix` |
| Name Prefix | `dcterms:source` | `https://schema.org/` |
| Name Prefix | `skos:exactMatch` | `https://schema.org/honorificPrefix` |
| Name Prefix | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-yahxccv0l1z6ykjxayzkdlkq` |
| Name Suffix | `dcterms:publisher` | `https://axius-sdc.com` |
| Name Suffix | `dcterms:identifier` | `https://axius-sdc.com/library/default/name-suffix` |
| Name Suffix | `dcterms:source` | `https://schema.org/` |
| Name Suffix | `skos:exactMatch` | `https://schema.org/honorificSuffix` |
| Name Suffix | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-l509t0zajfl5atns64d5kl97` |
| Surname (Person) | `dcterms:publisher` | `https://axius-sdc.com` |
| Surname (Person) | `dcterms:identifier` | `https://axius-sdc.com/library/default/surname-person` |
| Surname (Person) | `dcterms:source` | `https://schema.org/` |
| Surname (Person) | `skos:closeMatch` | `http://www.wikidata.org/entity/Q101352` |
| Surname (Person) | `skos:exactMatch` | `https://schema.org/familyName` |
| Surname (Person) | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-jc1lfk3ovt6l8frhxvx8b669` |
| Name Use | `dcterms:publisher` | `https://axius-sdc.com` |
| Name Use | `dcterms:source` | `http://hl7.org/fhir/R4/` |
| Name Use | `dcterms:identifier` | `https://axius-sdc.com/library/default/name-use` |
| Name Use | `skos:exactMatch` | `http://hl7.org/fhir/name-use` |
| Name Use | `prov:wasRevisionOf` | `https://semanticdatacharter.com/ns/sdc4/mc-m3ds67as49k3pnem1cvyfojg` |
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
I have an SDC4-compliant data model called "Civil Registry 4.6.2" and need help
creating a data entry application.

**Attached Files:**
- XML Schema (dm-m08y9e1rl63z28su94pe7g5j.xsd)
- Example instance (dm-m08y9e1rl63z28su94pe7g5j.xml)
- HTML documentation (dm-m08y9e1rl63z28su94pe7g5j.html)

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
"Civil Registry 4.6.2" SDC4 schema (dm-m08y9e1rl63z28su94pe7g5j.xsd).
Include CSV import, SQLite storage, forms with validation, and a data browser.
Use the sdcvalidator library for full SDC4 XML validation.
```

**React/Next.js Web App:**
```
Build a React/Next.js application with a REST API backend for the
"Civil Registry 4.6.2" schema (dm-m08y9e1rl63z28su94pe7g5j.xsd).
Frontend: data entry forms and browser using the schema structure.
Backend: Node.js/Express with PostgreSQL for storage.
```

**Django Admin Interface:**
```
Generate Django models from the "Civil Registry 4.6.2" SDC4 schema (dm-m08y9e1rl63z28su94pe7g5j.xsd)
with a custom admin interface.
Each cluster should be a Django model with appropriate field types.
Include CSV import/export via Django admin actions.
```

**REST API Only:**
```
Create a FastAPI REST API for the "Civil Registry 4.6.2" data model (dm-m08y9e1rl63z28su94pe7g5j.xsd).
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
validator = SDC4Validator('dm-m08y9e1rl63z28su94pe7g5j.xsd')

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
validator = SDC4Validator('dm-m08y9e1rl63z28su94pe7g5j.xsd')
recovered_tree = validator.validate_with_recovery('data.xml')
validator.save_recovered_xml('recovered_data.xml', 'data.xml')
```

**Note**: XML validation is completely optional. You can build applications
using only JSON, implement custom validation, or add sdcvalidator later.

## GQL Graph Database Usage

The `dm-m08y9e1rl63z28su94pe7g5j.gql` file contains GQL CREATE statements for property
graph databases (e.g., Neo4j, Amazon Neptune, TigerGraph).

### Loading into Neo4j

```cypher
// Load the GQL file content
// Copy the CREATE statements from dm-m08y9e1rl63z28su94pe7g5j.gql into the Neo4j browser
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

The `dm-m08y9e1rl63z28su94pe7g5j.html` file contains human-readable descriptions,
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
