# Approved diagrams

| Diagram | Approved source | Report export |
| --- | --- | --- |
| Use Case Diagram, baseline v1.0 | [PlantUML](use-case-diagram.puml) | [SVG](use-case-diagram.svg) |
| Class Diagram | [PlantUML](class-diagram.puml) | [SVG](class-diagram.svg) |
| Entity Relationship Diagram | [PlantUML](../database/erd.puml) | [SVG](../database/erd.svg) |

The use case source is unchanged. The Class Diagram and ERD sources are byte-for-byte copies of the approved supplied files, including all attributes, methods, cardinalities and hidden vertical layout constraints. No design changes were made to resolve the [consistency questions](../database/README.md).

## Validation and rendering

All three diagrams passed PlantUML syntax validation and SVG generation with exit code 0, using **PlantUML 1.2026.10**, Java 17 and the bundled **Graphviz 2.44.1** on Windows. The JAR came from the [official free PlantUML release](https://github.com/plantuml/plantuml/releases/tag/v1.2026.10); its SHA-256 matched the published release-asset digest: `e9bc9e6b2eb715e8c0c929f3dcb5fc1923be13f37599b09c293c66d354e88686`. Tooling was kept in a temporary directory, outside Git. No rendering service was used.

With a local `plantuml.jar`, run from the repository root:

```text
java -jar plantuml.jar -charset UTF-8 -checkonly -failfast2 docs/uml/use-case-diagram.puml docs/uml/class-diagram.puml docs/database/erd.puml
java -DPLANTUML_LIMIT_SIZE=30000 -jar plantuml.jar -charset UTF-8 -tsvg -failfast2 docs/uml/use-case-diagram.puml docs/uml/class-diagram.puml docs/database/erd.puml
```

See the [PlantUML command-line documentation](https://plantuml.com/command-line). The raised size limit accommodates the detailed Class Diagram without editing its layout. SVGs are scalable report assets; they do not prove semantic agreement between the diagrams or implementation correctness.

No additional diagrams were created. Component/deployment diagrams and the planned [sequence](sequence/README.md), [activity](activity/README.md) and [state](state/README.md) diagrams remain future work. Application development and database implementation have not started.

See [functional requirements](../requirements/functional-requirements.md), [traceability](../project/requirements-traceability.md) and the [roadmap](../project/roadmap.md).
