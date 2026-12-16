<!-- Auto-generated from osdk/ontology.mts + osdk/ontology.oac.kotoba. Do not hand-edit. -->
# com-junkawasaki/researcher — Palantir OSDK & Kotoba OaC

- **Ontology RID**: `ri.ontology.main.ontology.com-junkawasaki-researcher-v1`
- **Display Name**: Researcher Artifact Registry
- **Verification State**: `hypothesis`
- **Canonical Interface**: `gov.DomainGovernedArtifact` (zero local interface duplication)
- **Canonical Parent Target**: `oac.SekaiShushuDomain`
- **Cross-Ontology Links (2)**: `researcherArtifactRegistryToRepositoryAnchor` -> `gov.RepositoryAnchor`, `researcherArtifactRegistryToCanonicalParent` -> `oac.SekaiShushuDomain`
- **Indexed Markdown Artifacts**: 1 (`osdk/docs-manifest.oac.kotoba`)

## Local ObjectTypes (6)
- `ResearchArtifact` (PK: `entityId`) — A single research output such as a Jupyter notebook, dataset, or written finding.
- `ResearchDomain` (PK: `entityId`) — A high-level discipline or field of study that groups related artifacts.
- `ResearchFinding` (PK: `entityId`) — A specific conclusion, insight, or result derived from one or more artifacts.
- `Methodology` (PK: `entityId`) — A documented approach, technique, or framework used to produce research artifacts.
- `CollaborationThread` (PK: `entityId`) — A discussion or exchange of ideas connecting researchers or artifacts across domains.
- `GovernanceRecord` (PK: `entityId`) — An audit or approval record tracking the lifecycle state of a research artifact.
