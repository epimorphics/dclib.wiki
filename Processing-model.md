_Note: these pages are design outlines, only a small subset may be implemented._

## Invocation

Available as a direct java call but intended for use in web applications. 

Inputs:
   * source csv
   * optional converter name
   * optional key/value pairs for customizing the conversion - some defined keys such as "base" for base URI
   * optional converter template (template.template) file
   * optional metadata file (metadata.ttl)
   * optional auxiliary template files (*.template)
   * optional auxiliary data files for reconciliation (_*.csv, *.ttl)
   * optional auxiliary java script files for use in template (*.js)
 
Web invocation:
   * supply converter names and key value pairs using query parameters
   * POST single csv file
   * POST single zip file containing source csv plus zero or more auxiliary files
   * POST multi-part form data containing source csv plus zero or more auxiliary files

Return options:
   * directly returns converted RDF as Turtle (200) or returns human readable HTML page of conversion errors (400)
   * return location of an asynchronous status monitor through which the processing progress can be tracked and eventually provides a URL for download of the result

## Processing model

The processing environment comprises:

   * the source csv to be converted
   * the top level template to apply (may be supplied in call, looked up by name from call or inferred from csv header row)
   * a set of named auxiliary templates
   * prefix mapping (service specific, plus any mappings defined in the metadata.ttl)
   * a set of named reconciliation source definitions which may refer to external services or to
      * a set of named csv tables
      * a set of named RDF graphs

This environment is assembled from templates, sources and data in the service itself (possibly both global and user specific) plus the invocation payload.

The source is then processed row by row (or record by record if go that route?).

Top level template is applied at each row, which may involve nested templates which may be conditional on the columns present.  Templates can output multiple resources per row.

Hierarchical templates may retain state of last prior parent for each level of hierarchy.

Resulting RDF is generated as a single graph (transparent whether in memory, stored or streamed). No direct access to generated RDF (TODO is that too much of a limitation? Might we need to refer to generated URIs for earlier rows?). The output also includes the metadata file if provided.