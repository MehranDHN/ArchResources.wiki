# Persian Architecture Digital Resources Repository

## Introduction
Welcome to the **Persian Architecture Digital Resources Repository**, a project dedicated to aggregating and organizing digital resources related to Persian architectural monuments. This repository leverages Semantic Web technologies, specifically RDF and OWL, to model and link digital resources, such as images, slides, engravings, and architectural plans, to their corresponding monuments. The ontology is designed to facilitate research, preservation, and education about Persian architecture by providing a structured knowledge base.

The repository integrates with external standards and resources:
- **Archnet** ([https://www.archnet.org](https://www.archnet.org)): The primary reference for monument data, where each monument has a unique Archnet ID.
- **Art & Architecture Thesaurus (AAT)**: Used for reconciliation of terms and concepts to ensure consistency and interoperability.
- **Wikidata**: Employed for linking entities to globally recognized identifiers, enhancing discoverability.
- **IIIF (International Image Interoperability Framework)**: Ensures that digital resources (e.g., images, slides) are IIIF-compliant for standardized access and presentation.
- **Taxonomy Tags**: Associates digital resources with specific subjects or themes, represented as instances of `mdhn:SubjectTerm`.

## Ontology Overview
The ontology, defined in the [Persian Architecture Ontology Turtle file](https://raw.githubusercontent.com/MehranDHN/ArchResources/refs/heads/main/Persian%20Architecture%20Ontology.ttl), structures the data with the following key components:
- **Namespace**: `mdhn:` (`<http://www.example.org/persian-architecture#>`)
- **Classes**: Represent core entities such as monuments, digital resources, and taxonomy terms.
- **Object Properties**: Define relationships between entities, such as linking monuments to digital resources or resources to taxonomy tags.
- **External Vocabularies**: Incorporates `owl`, `rdf`, `rdfs`, `foaf`, `bibo`, `qudt`, `dc`, `dcterms`, and `skos` for interoperability.

### Key Classes
1. **mdhn:CHABuilding**
   - Represents Persian architectural monuments (e.g., mosques, palaces).
   - Each instance is linked to a unique Archnet ID for reference.
   - Example: Jameh Mosque of Isfahan, Persepolis.

2. **mdhn:VisualArtwork**
   - Represents digital resources, such as images, slides, engravings, or architectural plans, related to Persian monuments.
   - All resources are IIIF-compliant to ensure standardized access and interoperability.
   - Example: A high-resolution image of a monument’s dome or an architectural blueprint.

3. **mdhn:SubjectTerm**
   - Represents taxonomy tags used to categorize digital resources by subject or theme.
   - Linked to AAT for standardized terminology.
   - Example: Tags like "Islamic architecture," "Tilework," or "Courtyard design."

4. **mdhn:Person**
   - Represents individuals (e.g., architects, photographers) associated with monuments or digital resources.
   - Example: A photographer who captured an image of a monument.

5. **mdhn:Organization**
   - Represents institutions (e.g., museums, universities) involved in creating or managing digital resources.
   - Example: A museum that digitized architectural plans.

6. **mdhn:Location**
   - Represents the geographical location of a monument.
   - Example: Isfahan, Shiraz.

### Object Properties
1. **mdhn:hasDigitalResource**
   - Links a `mdhn:CHABuilding` to its associated `mdhn:VisualArtwork` (e.g., a monument to its images or plans).
2. **mdhn:createdBy**
   - Connects a `mdhn:VisualArtwork` to a `mdhn:Person` or `mdhn:Organization` that created it.
3. **mdhn:locatedIn**
   - Associates a `mdhn:CHABuilding` with its `mdhn:Location`.
4. **mdhn:references**
   - Indicates that a `mdhn:VisualArtwork` describes or documents a specific `mdhn:CHABuilding`.
5. **mdhn:hasSubject**
   - Links a `mdhn:VisualArtwork` to one or more `mdhn:SubjectTerm` taxonomy tags for categorization.

## Data Sources and Reconciliation
- **Archnet**: The primary source for monument data. Each `mdhn:CHABuilding` is mapped to a unique Archnet ID, ensuring traceability to authoritative records.
- **AAT (Art & Architecture Thesaurus)**: Used to standardize terminology for `mdhn:SubjectTerm` instances, ensuring consistency in tagging and categorization.
- **Wikidata**: Entities (monuments, locations, etc.) are reconciled with Wikidata IDs to enhance global discoverability and interoperability.

## IIIF Compliance
All digital resources (`mdhn:VisualArtwork`) are IIIF-compliant, enabling:
- High-resolution image viewing with zoom and pan capabilities.
- Interoperable access across platforms and institutions.
- Integration with IIIF viewers for seamless presentation of images, slides, and architectural plans.

## Repository Structure
- **`/ontology`**: Contains the Turtle file (`Persian Architecture Ontology.ttl`) defining the ontology.
- **`/data`**: Stores RDF data files with instances of monuments, digital resources, and taxonomy tags.
- **`/images`**: Placeholder for IIIF-compliant images, slides, engravings, and architectural plans (to be added).
- **`/queries`**: Example SPARQL queries for exploring the knowledge graph.
- **`/docs`**: Documentation, including this Wiki and other guides.

## Images
The following images will be added to illustrate the repository’s content:
- **Slide Example**: A sample slide from a presentation about Persian architecture, showcasing a `mdhn:VisualArtwork` instance.
  - *Placeholder: [Slide Image to be added]*
- **Knowledge Graph Screenshot**: A visualization of the RDF knowledge graph, showing relationships between `mdhn:CHABuilding`, `mdhn:VisualArtwork`, and `mdhn:SubjectTerm`.
  - *Placeholder: [Knowledge Graph Screenshot to be added]*

## SPARQL Query Examples
Below are example SPARQL queries to demonstrate the capabilities of the RDF data in this repository. These assume the ontology and data are loaded into a triplestore (e.g., GraphDB, Apache Jena).

### Query 1: List Monuments and Their Digital Resources
**Purpose**: Retrieve all monuments and their associated IIIF-compliant digital resources.
```sparql
PREFIX mdhn: <http://www.example.org/persian-architecture#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?monument ?monumentLabel ?resource ?resourceLabel
WHERE {
  ?monument a mdhn:CHABuilding ;
            rdfs:label ?monumentLabel ;
            mdhn:hasDigitalResource ?resource .
  ?resource a mdhn:VisualArtwork ;
            rdfs:label ?resourceLabel .
}
```
**Expected Output**: A list of monuments (e.g., "Jameh Mosque") and their digital resources (e.g., "Photo of Jameh Mosque").

### Query 2: Find Resources by Taxonomy Tag
**Purpose**: Retrieve all digital resources tagged with a specific `mdhn:SubjectTerm` (e.g., "Islamic architecture").
```sparql
PREFIX mdhn: <http://www.example.org/persian-architecture#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?resource ?resourceLabel ?monument ?monumentLabel
WHERE {
  ?resource a mdhn:VisualArtwork ;
            rdfs:label ?resourceLabel ;
            mdhn:hasSubject ?subject ;
            mdhn:references ?monument .
  ?subject rdfs:label "Islamic architecture"@en .
  ?monument rdfs:label ?monumentLabel .
}
```
**Expected Output**: Digital resources tagged with "Islamic architecture" and their associated monuments.

### Query 3: Monuments by Location
**Purpose**: Find all monuments located in a specific city (e.g., Isfahan).
```sparql
PREFIX mdhn: <http://www.example.org/persian-architecture#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?monument ?monumentLabel ?locationLabel
WHERE {
  ?monument a mdhn:CHABuilding ;
            rdfs:label ?monumentLabel ;
            mdhn:locatedIn ?location .
  ?location rdfs:label "Isfahan"@en ;
            rdfs:label ?locationLabel .
}
```
**Expected Output**: A list of monuments in Isfahan, such as "Sheikh Lotfollah Mosque."

### Query 4: Resources by Creator and Taxonomy
**Purpose**: Identify digital resources created by a specific organization and tagged with a specific subject term.
```sparql
PREFIX mdhn: <http://www.example.org/persian-architecture#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?resource ?resourceLabel ?creatorLabel ?subjectLabel
WHERE {
  ?resource a mdhn:VisualArtwork ;
            rdfs:label ?resourceLabel ;
            mdhn:createdBy ?creator ;
            mdhn:hasSubject ?subject .
  ?creator rdfs:label "Isfahan Museum"@en ;
           rdfs:label ?creatorLabel .
  ?subject rdfs:label "Tilework"@en ;
           rdfs:label ?subjectLabel .
}
```
**Expected Output**: Resources created by Isfahan Museum tagged with "Tilework."

## Getting Started
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/MehranDHN/ArchResources.git
   ```
2. **Load the Ontology**: Import the Turtle file (`ontology/Persian Architecture Ontology.ttl`) into a triplestore.
3. **Add Data**: Populate the triplestore with RDF data for monuments, digital resources, and taxonomy tags.
4. **Run Queries**: Use the provided SPARQL queries or create new ones to explore the data.
5. **Add Images**: Upload IIIF-compliant images to the `/images` directory and update the Wiki with references to these images.

## Contributing
Contributions are welcome! To contribute:
- Submit pull requests with new RDF data, SPARQL queries, or documentation updates.
- Ensure all digital resources are IIIF-compliant and linked to Archnet IDs or Wikidata.
- Use AAT for taxonomy terms to maintain consistency.

## License
The repository is not explicitly licensed. Contact the repository owner for licensing details.

## Contact
For questions or suggestions, open an issue on the GitHub repository or contact the maintainer at [insert contact info, if available].

## Acknowledgements
- **Archnet**: For providing authoritative data on Persian architectural monuments.
- **AAT**: For standardized terminology.
- **Wikidata**: For global entity reconciliation.
- **IIIF Community**: For enabling interoperable digital resource access.

---
*Last updated: May 31, 2025*