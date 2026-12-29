## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> Argument Ontology (ARGO) · Independent study guide

[Explore Argument Ontology (ARGO) in WebVOWL](https://webvowl.thompsonaxiomata.com/#argo-official) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/argo/) · [Publisher resource](https://github.com/NCOR-Organization/Argument-Ontology)

v.4 development release · NCOR. Development version. Its BFO and CCO imports are not included. [Publisher download](https://raw.githubusercontent.com/NCOR-Organization/Argument-Ontology/67582e15b7e1c2fba0e03d88f9f417f49b22a962/Ontology/argo.ttl)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="Argument Ontology (ArgO) architecture: top level, argument"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/Argument-Ontology/"><img src="https://raw.githubusercontent.com/thompson-axiomata/Argument-Ontology/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of Argument Ontology (ARGO), vocabulary"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/Argument-Ontology/) · 16 classes, 23 properties |
| **Persistent IRI** | <https://ncor-network.org/argo/> (publisher namespace) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/argo> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/argo/> |
| **License** | [CC BY 4.0](https://github.com/NCOR-Organization/Argument-Ontology/blob/HEAD/LICENSE) |

Represent an argument, its premises and its conclusion. Two arguments can share a conclusion and keep their own premises.

```mermaid
flowchart LR
    A["Holiday schedule"] -->|"supports"| B["Library is closed"]
    B -->|"supported by"| C["Notice on the door"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [NCOR-Organization/Argument-Ontology](https://github.com/NCOR-Organization/Argument-Ontology) at [`67582e15b7`](https://github.com/NCOR-Organization/Argument-Ontology/commit/67582e15b7e1c2fba0e03d88f9f417f49b22a962). The diagram, documentation and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/Argument-Ontology/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=Argument-Ontology">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=Argument-Ontology">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=Argument-Ontology">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=Argument-Ontology">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=Argument-Ontology">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=Argument-Ontology">Book a call</a></p>

---

# Argument Ontology (ARGO)

ARGO is an OWL ontology for representing arguments, their premises and conclusions, and the acts of creating and presenting them.

Consider two arguments for the conclusion that the library is closed. One cites the holiday schedule. The other cites a notice on the door. In ARGO, both arguments can share the same conclusion while retaining their own premises.

[Project page](https://ncor-network.org/argo/) · [Ontology](Ontology/argo.ttl) · [Identifier registry](Identifiers/registry.csv) · [Usage guide](docs/usage.md)

## Open ARGO with CCO 2.2

This development version uses Basic Formal Ontology (BFO) and five modules from [Common Core Ontologies 2.2](https://github.com/CommonCoreOntology/CommonCoreOntologies/releases/tag/v2.2).

1. Download or clone this repository. From its root, run the following command with Python 3.9 or later and `curl` installed.

   ```sh
   python3 Tests/check.py --imports-only
   ```

2. Open [Ontology/argo.ttl](Ontology/argo.ttl) with the adjacent [XML catalog](Ontology/catalog-v001.xml). Keep the downloaded imports in place.
3. Try the [shared conclusion query](docs/usage.md#find-arguments-that-share-a-conclusion) on the [example data](Tests/argoTestCase.ttl).

The [CCO candidate review](https://github.com/CommonCoreOntology/CommonCoreOntologies/issues/990) identifies the exact ARGO revision submitted for evaluation.

## ARGO identifiers

The ontology IRI and term namespace are `https://ncor-network.org/argo/`. The [registry](Identifiers/registry.csv) maps all 39 original terms to their NCOR identifiers. If you use earlier IRIs, see [Migrate existing data](docs/usage.md#migrate-existing-data).

## Verify the alignment

With a JDK 17 or later installed, run `python3 Tests/check.py`. The [test guide](docs/usage.md#run-the-checks) covers offline use and known OWL 2 DL profile issues in the CCO imports.

See [Contributing](CONTRIBUTING.md) for how to propose a change, run the checks and find the first-order axioms and diagrams.

## License

The ARGO ontology and other ARGO documents in this repository are licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
Imported ontologies and other third-party materials retain their own license terms.
