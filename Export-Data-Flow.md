# Export Data Flow

This page details the export data flow for different scenarios.

The diagram below depicts the generic data flow from a tool X to support different tasks. It illustrates:

- what we are trying to achieve (export into a common format, so it can be possibly imported in other tools)
- what kind of steps should/could be taken to achieve this goal
- what kind of access/information can the common format provide (the more information & access to video, the more tools/features can be used by the importing tool)

![Image not found](https://github.com/CLARIAH/video-annotation-interoperability/blob/master/docs/diagrams/VAINT-export-flow.png)

Explanation:

- left side: the annotation tool to export from at least has annotations, MAY have tiers/groups, MAY have video metadata, MAY include a resolvable URI/IRI/URL to related video content
- middle part: steps you can take to export the annotation data. In the VAINT context, the first step MUST be included, the others COULD be taken as well, if desired/possible. The coloured blocks indicate what information is added onto the exported format
- right side: shows possible tools the data might go into. The coloured blocks indicate which data is required and which data is optional (indicated by "?")