# Narrative Spittoon Language (NSL) 1.1

**A unified XML-based file format standard for AI-augmented narrative generation**

[![Version](https://img.shields.io/badge/version-1.1-blue.svg)](https://github.com/username/nsl-standard)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

---

## Overview

Narrative Spittoon Language (NSL) is an XML-based file format standard designed to encapsulate all elements required for AI-assisted story creation within a single, portable `.nsl` file. NSL provides a structured, semantic framework for organizing world-building documents, character profiles, cognitive writing frameworks, technical specifications, and narrative content—enabling consistent, high-quality story generation across different AI systems and tools.

NSL was created to support the **Narrative Spittoon Inversion** methodology, a comprehensive workflow for AI-assisted story creation that emphasizes detailed world-building, character development, and reverse chronological narrative generation.

## Why NSL?

Traditional AI narrative generation workflows rely on scattered files across multiple formats (Markdown, JSON, plain text, Mermaid diagrams). This creates several problems:

- **Fragmentation**: Story elements spread across 15-30+ separate files
- **Inconsistency**: No standard format means every project structures files differently
- **Portability**: Difficult to share complete narrative projects
- **Tool Limitations**: Each tool must implement its own file management
- **Context Loss**: Cross-references and relationships between elements are implicit, not explicit
- **Series Chaos**: Multi-volume works require complex folder hierarchies

NSL solves these challenges by providing a **single-file standard** that captures all narrative elements with explicit relationships, making AI narrative projects portable, maintainable, and tool-agnostic.

## Key Features

### 🎯 Core Capabilities
- **Single File Format**: Complete narrative project in one `.nsl` XML file
- **Semantic Structure**: 9 major sections with defined relationships
- **Multi-Volume Support**: Native series/trilogy architecture with volume-specific states
- **Cross-Reference System**: Typed relationships between characters, locations, terms, and pages
- **Cognitive Frameworks**: Embedded AI guidance (narrative style, dialogue rules, quality assessment)
- **Timeline Integration**: Structured chronological event logs parallel to narrative
- **Rich Metadata**: Workflow tracking, generation history, quality scores

### 📚 Format Sections
1. **Metadata**: Project identification, versioning, authors
2. **ProjectManifest**: Navigation index and component descriptions
3. **CognitiveFrameworks**: AI writing instructions (NarrativeSpittoon, GhostWritingStyle, HolographicTutor)
4. **Universe**: World-building, history, culture, physics
5. **Characters**: Detailed profiles with psychology, speech patterns, series progression
6. **TechnicalSpecifications**: JSON-formatted technical details (locations, equipment, technology)
7. **VisualizationResources**: Mermaid diagrams, flowcharts, relationship maps
8. **ChronologicalTimeline**: Structured event log with cross-references
9. **StoryContent**: Narrative pages (single story) or multi-volume series with summaries

### 🔗 Advanced Features
- **Glossary System**: Categorized terminology with cross-references
- **Series Progression**: Track character states across volumes
- **Workflow Metadata**: Generation context, revision history, quality assessments
- **Alternative Formats**: Support for JSON/YAML versions of narrative elements
- **Validation Rules**: Schema compliance and relationship integrity
- **Backward Compatibility**: NSL 1.0 files valid in 1.1

## Quick Start

### Basic NSL File Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<NarrativeSpittoonLanguage version="1.1">
  <Metadata>
    <Title>My Story</Title>
    <Author>Your Name</Author>
    <Created>2025-10-18</Created>
  </Metadata>
  
  <ProjectManifest>
    <ComponentIndex>
      <Component name="World.md" category="universe" description="Story setting and history"/>
      <Component name="Characters.md" category="characters" description="Character profiles"/>
    </ComponentIndex>
  </ProjectManifest>
  
  <CognitiveFrameworks>
    <NarrativeSpittoon><![CDATA[
      <!-- Narrative style guidelines -->
    ]]></NarrativeSpittoon>
    <GhostWritingStyle><![CDATA[
      <!-- Writing style rules -->
    ]]></GhostWritingStyle>
    <HolographicTutor><![CDATA[
      <!-- Quality assessment system -->
    ]]></HolographicTutor>
  </CognitiveFrameworks>
  
  <Universe>
    <World><![CDATA[
      <!-- World-building content -->
    ]]></World>
  </Universe>
  
  <Characters>
    <Character id="protagonist">
      <Name>Alex</Name>
      <Summary>Brilliant scientist</Summary>
      <!-- More character details -->
    </Character>
  </Characters>
  
  <StoryContent type="single">
    <Pages>
      <Page number="0">
        <Content><![CDATA[
          <!-- Story content -->
        ]]></Content>
      </Page>
    </Pages>
  </StoryContent>
</NarrativeSpittoonLanguage>
```

## Documentation

### 📖 Core Documentation
- **[Full Specification](docs/NSL-1.1-specification.md)** - Complete technical specification
- **[Getting Started Guide](docs/getting-started.md)** - Step-by-step tutorial for creating your first NSL file
- **[Migration Guide](docs/migration.md)** - Upgrading from NSL 1.0 to 1.1
- **[Validation Rules](docs/validation.md)** - Schema compliance and best practices

### 💡 Examples
- **[Single Narrative Example](examples/single-story.nsl)** - Basic short story structure
- **[Trilogy Example](examples/trilogy.nsl)** - Multi-volume series with character progression
- **[Moonbase Example](examples/moonbase.nsl)** - Complete production narrative bucket conversion

### 🛠️ Tools & Integration
- **[Python Parser](tools/python/)** - Read and write NSL files programmatically
- **[Validation Tool](tools/validator/)** - Check NSL file compliance
- **[Format Converter](tools/converter/)** - Convert legacy narrative buckets to NSL

### 🤝 Community
- **[Contributing Guide](CONTRIBUTING.md)** - How to contribute to the standard
- **[Discussions](https://github.com/username/nsl-standard/discussions)** - Ask questions and share ideas
- **[Issue Tracker](https://github.com/username/nsl-standard/issues)** - Report bugs or request features

## Use Cases

### ✍️ AI-Assisted Story Creation
Use NSL with Large Language Models (Claude, GPT-4, etc.) to:
- Generate narrative content with consistent world-building
- Maintain character voice across long-form fiction
- Write stories in reverse chronological order (Narrative Spittoon Inversion)
- Track character development across multi-volume series

### 📱 Application Development
Build tools that:
- Parse and display narrative project structures
- Provide visual editors for NSL files
- Generate story content using embedded cognitive frameworks
- Validate narrative consistency and cross-references

### 🎮 Interactive Fiction
Create dynamic story experiences:
- Choose-your-own-adventure branching narratives
- Character-driven procedural storytelling
- Multi-path story generation with shared universe
- State management for persistent story worlds

### 📚 Publishing Workflows
Streamline production:
- Convert manuscripts between formats
- Maintain series continuity (character states, timeline)
- Track revision history and quality assessments
- Generate supplementary materials (glossaries, character guides)

## The Narrative Spittoon Inversion Methodology

NSL was designed to support a specific AI narrative workflow:

1. **Interview & LoreBook Creation**: Structured 20-question interview to build comprehensive world knowledge
2. **Artifact Distillation**: Generate specialized documents (world, characters, speech styles, technical specs)
3. **Cognitive Framework Setup**: Configure AI writing guidelines and quality assessment
4. **Reverse Generation**: Write story from ending to beginning (page5 → page0)
5. **Refinement Passes**: Apply speaking style, smoothing, and quality improvements

For more details, see **[The Narrative Spittoon Inversion Workflow](docs/workflow.md)**.

## Version History

### NSL 1.1 (Current)
- Added `ProjectManifest` section for navigation
- Multi-volume/series support with `Volume` hierarchy
- Enhanced `Character` schema (psychology, narrative function, series progression)
- Cross-reference system with typed relationships
- `ChronologicalTimeline` section for structured event logs
- Workflow metadata and generation tracking
- Backward compatible with NSL 1.0

### NSL 1.0 (Legacy)
- Initial specification
- Basic 8-section structure
- Single narrative support only

## Technical Specifications

- **Format**: XML 1.0, UTF-8 encoding
- **File Extension**: `.nsl`
- **Schema**: Available at [schema/nsl-1.1.xsd](schema/nsl-1.1.xsd)
- **MIME Type**: `application/vnd.narrativespittoon+xml`
- **Validation**: XML validation + relationship integrity checks

## License

NSL is released under the MIT License. See [LICENSE](LICENSE) for details.

## Citation

If you use NSL in your research, tools, or publications, please cite:

```
Citation format:
Author Name(s). (2025). Narrative Spittoon Language (NSL) 1.1: 
A Unified XML Standard for AI-Augmented Narrative Generation. 
GitHub repository: https://github.com/MushroomFleet/NSL-narrative-spittoon-language

BibTeX:
@software{nsl_narrative_spittoon_language,
  author = {[Drift Johnson]},
  title = {Narrative Spittoon Language (NSL) 1.1},
  year = {2025},
  url = {https://github.com/MushroomFleet/NSL-narrative-spittoon-language},
  version = {1.1}
}
```

---

**Maintained by**: [Drift Johnson/ScuffedEpoch]  
**Contact**: [hello@scuffedepoch.com]  
**Website**: [https://www.scuffedepoch.com](https://www.scuffedepoch.com)

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
