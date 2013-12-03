_Note: these pages are design outlines, only a small subset may be implemented._

Current design expresses the templates in JSON.

Templates can be built out of other templates. This provides both reuse and structuring of optional processing.

## Template types

### Common

All template types allow basic metadata:

    {
        "name" : "t1",
        "description" : "I am a template",
        "required" : ["c1, ...],
        "sources" : [ {source}, ....]
    }

The `required` field describes which columns or variable bindings must be present in the data for the template to apply.
May be auto generated the template description, need not be explicitly provided. If it is provided then can override the auto generation - may add columns which act as signals but don't generate output, or imply that columns are optional. Used in testing template applicability for setting up processing but also in conditional application of template in e.g. hierarchy processing.

### Composite

    {
        "templates" : [...],
        "optional-templates" : [...]
    }

If one of `templates` doesn't match the row then that's an error. The entries in the list can be nested template objects or strings which refer to the table to known templates (see [[Processing model]]).
        
### Resource map

    {
        "@id" : "uri-pattern", 
        "uri-pattern" : "value-pattern",
        ...
    }

Generates a single resource with a set of property values. All the keys except `@id` are treated as URI patterns defining the property to attach. Value patterns can generate multiple values.

### Nested hierarchy

    {
        "parent-link" : "<org:subOrganizationOf>" ,
        "child-link" : "<org:hasSubOrganization>" ,
        "_1" : { template for level 1 entries } ,
        "_2" : { template for level 2 entries } ,
        ...
    }

Use this for hierarchies like organization trees or SKOS concept schemes. For any level in the hierarchy a set of columns provides the information to describe it (name, id etc). Different columns are used for different levels with a blank in the parent column. For example:

id1 | name1 | id2 | name2
---|---|---|---
1 | region 1 | | 
 | | 1a | area a
 | | 1b | area b
2 | region 2 | | 
 | | 2a | area a

Note that it's possible to structure the layout and templates so that some information is always in the same columns at every level. Just need at least one column per level to signal what level it's at.

### Parameterized template

    {
        "bind" : {"parameter-name" : "pattern", ...},
        "template" : "template-name"
    }

Applies the named template in a context in which the variable `parameter-name` is bound to a pattern value, which may be simply a column value. This allows a template to be reused on data with different column names. 

### Data Cube map

TBD  Give URI of a DSD in the metadata and somewhere provide the mapping from component to column.

### Top level

Top level of specification can be an array of templates, all of which are required.

## Value patterns

URI template:

    "<http://example.com/{pattern}/{pattern}>"

If, after pattern substitution, this looks like a qname then any prefixes will be expanded.

Reverse property template:

    "^<http://example.com/{pattern}/{pattern}>"

Literal template:

    "I {pattern} am a literal"

The datatype of the resulting literal is defined by the pattern processing but uses linkedcsv conventions for integers, decimals and data-times (other than year). So: `"42"` is an integer `"string(42)"` is a string.

### Patterns

    column
    'string'
    42
    object.method(expr, ...)
    fn(expr,expr,...)
    = javascript

### Functions

name | action
--- | ---
`x.toString90` | coerce to string
`x.toLowerCase()` | map case of a string
`x.toUpperCase()` | map case of a string
`x.toSegment()` | convert string to safe URI segment
`lang(p,'en')` | language tagged literal
`integer(p)` | coerce to integer
`year(p)` | coerce to xsd:gyear
`x.split(',')` | split into an array of values where regex? matches
`$row.number` | row number
`$row.uuid` | uuid corresponding to row
`$row.bnode` | blank node corresponding to row
`$row.bnode(p)` | blank node for this row identified by pattern
`asList(p)` | convert single or array of values into an RDF list value
`lookup(p, source)` | convert to a URI by lookup in source map
`lastsegment(p)` | last segment of of URI or URI shaped string
`regex(p, regex)` | first capture group of a regex

Redesign to use dot notation.

### Column reference

Column names are normalized, fold to lower case, replace white space sequences and punctuation with "_". 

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




