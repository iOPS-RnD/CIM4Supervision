# CIM4Supervision

CIM extension for power system supervision with enhanced PMU support.

> [!NOTE]
> CIM4Supervision is a collaborative development initiative, not an established standard. Its content is work in progress.

## Purpose and scope

CIM4Supervision aims to modernise and extend the existing CIM Operations model to support advanced power system supervision across transmission and distribution systems. The primary driver is to enhance CIM support for Phasor Measurement Units (PMUs), synchrophasor measurements and Wide Area Monitoring Systems (WAMS). The development builds on the existing CIM standards (IEC 61970 and IEC 61968), the Common Grid Model Exchange Standard (CGMES) and the ENTSO-E Network Code Profiles (NCP).

## Key areas of development

- measurement and observation modelling;
- sensors, measurement arrangements and observation points;
- PMU and synchrophasor measurement integration;
- real-time and near-real-time power system supervision;
- monitoring of operational states and available capabilities;
- alignment between network models, measurements and state estimation;
- support for advanced monitoring and analytics.

## Objective

The objective is to provide a harmonised information model for power system supervision, independent of measurement technology, communication protocols and application implementations.

## Relationship to standards

The work builds on:

- the Common Information Model, IEC 61970 and IEC 61968;
- the Common Grid Model Exchange Standard (CGMES), as published in the [CGMES Library](https://www.entsoe.eu/data/cim/cim-for-grid-models-exchange/) and in [entsoe/CGMES-AP](https://github.com/entsoe/CGMES-AP);
- the ENTSO-E Network Code Profiles (NCP), published in [entsoe/NC-AP](https://github.com/entsoe/NC-AP);
- IEC 61850, where relevant.

The work aims to stay aligned with the standardisation activities of IEC TC57.

Existing standardised concepts are reused wherever they apply, and are referenced with links to their authoritative sources rather than copied. They are kept clearly separate from the extensions proposed here.

## Structure and syntax

| Folder              | Meaning              | PROF role                                                             | Master format | Generated formats |
|---------------------|----------------------|-----------------------------------------------------------------------|---------------|-------------------|
| `voc/`              | Vocabulary           | role:vocabulary                                                       | Turtle        | RDF/XML, JSON-LD  |
| `cons/`             | Constraints          | role:constraints (and role:validation)                                | Turtle        | RDF/XML, JSON-LD  |
| `prof/`             | Profile descriptions | prof:Profile (the profile itself, with its resources and their roles) | Turtle        | RDF/XML, JSON-LD  |
| `rule/`             | Reasoning rules      | rules (a custom role: DX-PROF has no standard role for rules)         | Turtle        | RDF/XML, JSON-LD  |
| `schema/avro/`      | Schemas              | role:schema                                                           | Avro schema   | none              |
| `example/instance/` | Instance examples    | role:example                                                          | TriG          | CIM XML, JSON-LD  |
| `docs/`             | Documentation        | role:specification and role:guidance                                  | AsciiDoc      | none              |

The master and generated formats are explained in [Serialisation and distribution](docs/SerialisationAndDistribution.adoc), and the file names in [Application profile naming](docs/ApplicationProfileNaming.adoc).

## Expected results

The results will be described in AsciiDoc in [docs/](docs/).

## Namespace

The namespace URI is to be decided.

## Companion repository

[CIM4Disturbance](https://github.com/iOPS-RnD/CIM4Disturbance): CIM extension for disturbance modelling with PMU-based detection.

## Path to standardisation

The copyright holder is Statnett. The content is published under Apache-2.0, so ENTSO-E may embed it in the Network Code Profiles and UCA in the CIM, under the terms of that licence.

The intention is then to offer the content to IEC for inclusion in IEC standards. Statnett, as copyright holder, grants IEC the necessary rights for the content concerned, and retains the right to use that content itself.

The details of the IEC step follow IEC's own rules. They will be described more fully later, with a reference to the relevant IEC document.

## Contributing

Issues and pull requests are welcome. Task titles follow the [task naming](https://github.com/iOPS-RnD/.github/blob/main/profile/README.md#task-naming) of the organisation.

By contributing, you agree that your contribution is licensed under Apache-2.0 and may be submitted, as part of this work, to ENTSO-E, UCA and IEC for standardisation.

## Licence

Unless a file states otherwise, the content of this repository is licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0) (Apache-2.0). See [LICENSE](LICENSE).
