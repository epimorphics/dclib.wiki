_Note: these pages are design outlines, only a small subset may be implemented._

Current design expresses the templates in JSON.

Templates can be built out of other templates. This provides both reuse and structuring of optional processing.

## Template types

### Common

All template types allow basic metadata:

    {
        "name" : "t1",
        "description" : "I am a template",
        "columns" : ["c1, ...],
        "sources" : [ {source}, ....]
    }

The `columns` field describes which columns must be present in the data for the template to apply.
May be auto generated the template description, need not be explicitly provided.

### Composite

    {
        "required" : [...],
        "optional" : [...]
    }

If a required template doesn't match the row then that's an error. The entries in the list can be nested template objects or strings which refer to the table to known templates (see [[Processing model]]).
        
### Resource map

    {
        "@id" : "uri-pattern", 
        "uri-pattern" : "value-pattern",
        ...
    }

Generates a single resource with a set of property values. All the keys except `@id` are treated as URI patterns defining the property to attach. Value patterns can generate multiple values.

### Data Cube map

TBD  Give URI of a DSD in the metadata and somewhere provide the mapping from component to column.

## Value patterns

URI template:

    "<http://example.com/{pattern}/{pattern}>"

If, after pattern substitution, this looks like a qname then any prefixes will be expanded

Literal template:

    "I {pattern} am a literal"

The datatype of the resulting literal is defined by the pattern processing but uses linkedcsv conventions for integers, decimals and data-times (other than year). So: `"42"` is an integer `"string(42)"` is a string.

### Patterns

    $column
    string
    42
    fn(pattern,pattern,...)
    = javascript

### Functions

name | action
--- | ---
`string(p)` | coerce to string
`lang(p,'en')` | language tagged literal
`integer(p)` | coerce to integer
`year(p)` | coerce to xsd:gyear
`split(p,',')` | split into an array of values where regex? matches
`$row` | row number
`$uuid` | uuid corresponding to row
`bnode(p)` | blank node for this row identified by pattern
`slug(p)` | convert string to safe URI segment
`lookup(p, source)` | convert to a URI by lookup in source map

### Column reference

Column names are normalized, fold to lower case, replace white space sequences and '(' ')' with "_".

## Sources

### Lookup in graph or remote SPARQL endpoint:

    {
        "source-type" : "graph | sparql",
        "source-id"  : "uri or local name",
        "path"  : "sparql path"
    }

The path is a SPARQL path expression, which can use prefixes from the prefix environment, which connects the resource to the key value being looked up.

### Lookup in named table 

    {
        "source-type" : "table",
        "key"  : "key column name",
        "value"  : "value column name"
    }

### Use open-refine style reconciliation API

    {
        "source-type" : "reconcile",
        "source-id"  : "url",
        "threshold"  : "confidence value threshold"
    }




