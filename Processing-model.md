## Basic processing model

    context x template x CSV stream -> StreamRDF

### Context

This provides:

element | Notes
--- | ---
templates | set of global templates that can be called by name
bindings | set of default global variable bindings
prefixes | default RDF prefix mapping
sources | set of reconciliation sources that can be referred to by templates
parent | parent context

In the command line tool there is no global context.

In a web service version we would expect a nest of contexts with default global context extended by a user- or project- specific context.

### Template

The template can be a _composite_ template which allows for variable bindings and in-line definition of other sources and templates.

See [[Template language]]

### Processing

If there are any _one-off_ templates these are run to general global data/datadata.

Then the input is processed one line at a time to generate a set of triple outputs. Hierarchical templates may retain state of last prior parent for each level of hierarchy.

Triples only at this point. No support for multiple named graphs from a single process.

The outputs can be streamed or aggregated into an RDF model.

## Web service packaging

_Not implemented_
 
Web invocation:
   * supply converter names and key value pairs using query parameters
   * POST single csv file
   * POST single zip file containing source csv plus zero or more templates and auxiliary files
   * POST multi-part form data containing source csv plus zero or more auxiliary files

Return options:
   * directly returns converted RDF as Turtle (200) or returns human readable HTML page of conversion errors (400)
   * return location of an asynchronous status monitor through which the processing progress can be tracked and eventually provides a URL for download of the result

## Command line packaging

    java -jar dclib.jar [--debug] main-template.json [aux-template.json ...] data.csv 

Takes a template (which may be composite), zero or more auxilliary templates which can be referred to by name from the main template, and transforms the given csv file to generate a ttl result on stdout (or a set of error messages).