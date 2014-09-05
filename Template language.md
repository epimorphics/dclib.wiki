Current design expresses the templates in JSON.

Templates can be built out of other templates. This provides both reuse and structuring of optional processing.

## Template types

### Common

All template types allow basic metadata:

    {
        "name" : "t1",
        "description" : "I am a template",
        "required" : ["c1, ...],
    }

The `required` field describes which columns or variable bindings must be present in the data for the template to apply. The field itself is optional. Used in testing template applicability for setting up processing but also in conditional application of template in e.g. hierarchy processing.

### Composite

Provides a top level packaging of a set of templates.

    {       
        "type"  : "Composite",
        "bind" : {"var" : "value"},
        "prefixes" : {"prefix" : "uri", ...},
        "oneOffs" : [...],   # array or inline template object
        "templates" : [...],   # array or inline template object
        "referenced" : [...],  
        "sources" : [ {source}, ....]
    }

The value for each of `oneOffs` and `templates` can be a simple template object or an array of templates, each entry in the array can be an inline template or a name (found in referenced or the wider execution environment).

The _one-offs_ templates are run once (each) on the overall data set. They are useful as a way to generate metadata on the overall collection. The environment in which they run will contain a *peek* at the first row of column values.

The _templates_ are run on each row of data, any templates that don't match are skipped silently. If no template matches that's an error.

The _referenced_ templates are there to resolve template names used in the other templates.

### Bindings

Both `Composite` and `Let` (*parameterized*) maps allow you to bind variables which can be used in the subsequent template (and any templates that calls).

In both cases the bindings can either be an object of the form:

    { 
      "variable-name" : "pattern",
      "variable-name2" : "pattern2",
    }

Or can be an array of such bindings objects. In the case of an array then each object later in the array can see bindings created by objects earlier in the array. 

### Resource map

    {
        "@id" : "uri-pattern", 
        "uri-pattern" : "value-pattern",
        ...
    }

Generates a single resource with a set of property values. All the keys except `@id` are treated as URI patterns defining the property to attach. Value patterns can generate multiple values.

### Nested hierarchy

    {
        "type" : "Hierarchy",
        "parentLink" : "<org:subOrganizationOf>" ,
        "childLink" : "<org:hasSubOrganization>" ,
        "topLink" : "<skos:hasTopConcept>" ,
        "invTopLink" : "<skos:topConceptOf>" ,
        "0" : { template for top level entries } ,
        "1" : { template for second level entries } ,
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
        "type" : "Let",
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
    "lang {pattern} string@en"
    "non-lang string@@en"
    "non-lang string\\@en"
    "foo^^xsd:string"
    "foo^^<http://example.com/literal>"
    "not typed string\\^^rest of string"

Any of the special characters ('<', '>', '^', '{', '}') may be used in a plain string by means of the '\' escape character. To put a '\' in a JSON string you need "\\" because \ is also used at the JSON level. So for example:

    "\\<foo>"

is an plain literal "<foo>" not a URI resource.

The backslash escaping only applies to those special characters, in other cases it appears in the string as a `\`. This is useful when defining things like regular expressions.

### Patterns

Supports an [jexl](http://commons.apache.org/proper/commons-jexl/reference/syntax.html) expression, such as:

    column
    'string'
    42
    object.method(expr, ...)
    fn(expr,expr,...)

### Values

In the expression then the values of data cells are represented as wrapped objects which support some useful method operations listed below.

The source value of a cell will be automatically coerced to numbers or dates if they syntactically look like the corresponding type. To override this use an explicit `asString()` call in the pattern. This processing follows the linked CSV conventions and supports:

   * xsd:integer `[0-9]+`
   * xsd:decimal `[0-9]+\\.[0-9]+`
   * xsd:double `[0-9]+(\\.[0-9]+)?[eE][-+]?[0-9]+(\\.[0-9]+)?`
   * xsd:dateTime
   * xsd:date
   * xsd:time
   * xsd:gYearMonth

The expression evaluator can also handle raw java values. To extract the raw java value from a wrapped object use `x.value`. So, for example, to use arithmetic on a cell that looks like a number you would use a pattern such as `{x.value + 1}`.

### Value methods

name | action
--- | ---
`x.asString()` | coerce to string
`x.toString()` | coerce to a raw java string
`x.asNumber()` | coerce to number (or report an error if this is not possible)
`x.asBoolean()` | coerce to (raw) boolean 
`x.asDate('xsd:type')` | coerce to a date or time of the given type - supports `xsd:dateTime`, `xsd:date`, `xsd:time`, `xsd:gYearMonth`, `xsd:gYear`
`x.asDate('format', 'xsd:type')` | parse a value as a date or time, the range of xsd types supported is as above, the format string can be a series of format options separated by &#124;, each format option follows the [Joda Time conventions](http://www.joda.org/joda-time/apidocs/org/joda/time/format/DateTimeFormat.html)
`x.value` | return the underlying raw java value for a wrapped value
`x.toLowerCase()` | map case of a string
`x.toUpperCase()` | map case of a string
`x.toSegment()` | convert string to safe URI segment (uses '_' in place of punctuation)
`x.toSegment('x')` | convert string to safe URI segment, as `toSegment()` but then replaces '_' by the given string
`x.toCleanSegment()` | variant on toSegment('-') which converts to lower case, strips `'` characters, reduces remaining sequences of punctuation to a single '-' and strips any trailing "-"
`x.format('%05d')` | format the underlying java value as string using the formatting commands from [java.util.Formatter](http://docs.oracle.com/javase/7/docs/api/java/util/Formatter.html)
`x.split(',')` | split into an array of values where regex? matches
`$row.number` | row number
`$row.uuid` | uuid corresponding to row
`$row.bnode` | blank node corresponding to row
`$row.bnode(p)` | blank node for this row identified by pattern
`x.map('source')` | convert to a URI by lookup in source map
`x.map('source', true)` | convert to a URI by lookup in source map, a valid result is required if the match can't be find then that's an error
`x.map(['source1', ... 'sourcen'], default)` | convert to a URI by lookup in sequence of source maps, if it fails to match in any of them then returns the default value (which can be `nullValue()` or `abort()`)
`x.lastSegment(p)` | last segment of of URI or URI shaped string
`x.substring(start)` | sub string which omits the first `start` characters
`x.substring(start, end)` | sub string from `start` to `end` index
`x.regex(regex)` | first capture group of a regex
`x.matches(regex)` | true if the regular express matches the lexical form of the value
`x.replaceAll(regex, replacement)` | replace all occurrences of a regular expression in the lexical form
`x.year` `x.month` `x.day` `x.hour` `x.minute` `x.fullSecond` `x.second` | access the components of a date or date time. The `fullSecond` is the integer number of full seconds whereas the `second` value is a decimal including fractional seconds
`x.referenceTime()` | for a date or dateTime this a injects a set of output triples describing the corresponding day, month and year using the reference time ontology and URI set, it returns the date value as a reference time resource (an instant or a day)
`x.fetch()` | treats x as a URI, fetches that as RDF and injects and returned statements into the output graph
`x.fetch('prop', ... 'prop')` | fetches the RDF from x as above but only injects the values of the given properties into the output graph
`x.datatype('xsd:short')` | return x as an RDF typed literal whose type URI is the given string, prefix expansion is done and xsd: is always support as a default prefix
`x.lang('en')` | coerce to a language tagged literal (using trailing `@en` may be easier)
`round(2.7)` | round a number to an integer
`nullValue()` | The result is treated the same way that a missing value in a data cell is treated (see below)
`value(expr)` | Wrap a plain value for further scripting
`print(expr)` | Log the value of the expression to the execution trace and return it. Useful for template development to check whether a value is what you expect
`abort()` | Abort the current pattern evaluation and template

If working with raw values (e.g. `{'foo' + bar}`) then the result will be converted to an RDF literal. For additional control over this there are two global functions:

Function | Use 
---|---
`lang(value, 'en')` | Convert a raw result into a language-tagged literal (using trailing `@en` may be easier)
`datatype(value, 'xsd:integer')` | Convert a raw result in a typed literal of the given xsd: type 

### Column reference

Column names are normalized, fold to lower case, replace white space sequences and punctuation with "_". 

### Missing values

Often source data has empty values for certain columns.

The default processing is that a missing value simply results in values derived from it being missed from the results, but the rest of the template still applies. For example, given data:

label | notation | description
---|---|---
entry1 | 1 | A description for entry 1
entry2 | 2 |

Then a template:

    {
        "name" : "simple-skos",
        "@id" : "<{$base}{notation}>",
        "<rdf:type>" : "<skos:Concept>",
        "<skos:notation>" : "{notation}",
        "<dct:description>" : "{description}",
        "<skos:prefLabel>" : "{label}"
    }

will generate output like:

    <http://example.com/1>  a  skos:Concept ;
        skos:notation "1";
        skos:prefLabel "Entry 1;
        dct:description  "Description for 1" .

    <http://example.com/2>  a  skos:Concept ;
        skos:notation "2";
        skos:prefLabel "Entry 2" .

Whereas if the `notation` value were missing then there would be no output for that row because the resource URI could not be constructed. For safety, if no template successfully generates applies to a given row then the whole process is deemed to have failed. 

Using the `required` field you can force the template to explicitly test that a value is present for the given row before applying the template. So if `description` were required then the template would not apply to the second row in this example and the processing would fail unless there were any alternative template which did match.

## Sources

### Lookup in a CSV table

    {
        "sourceType" : "CSV",
        "source" : "filename",
        "key"  : "key column name",
        "value"  : "value column name",
        "makeURI" : true  
    }

`makeURI` is an optional flag which, if true, will cause the result value to be treated as a URI. Without this then only values enclosed in "<...>" will be treated as URIs.

### Lookup in an RDF graph

    {
        "sourceType" : "RDF",
        "source" : "filename",
        "key"  : "property whose value will be matched",
        "value"  : "property whose value is the result, omit if the root resource is the result",
        "type" : "optional rdf:type which all matches are required to have",
        "enrich" : "*"
    }

The `enrich` value is optional. It causes additional properties of the matched resource to be retrieved from the graph and added to the conversion output. If the spec is `*` then a description of the matched result will be added to the output RDF. If it is a property name or list of property names then just the value(s) of those properties will be added.

### Lookup in graph or remote SPARQL endpoint:

    {
        "sourceType" : "sparql",
        "source"  : "uri",
        "path"  : "sparql path"
    }

The path is a SPARQL path expression, which can use prefixes from the prefix environment, which connects the resource to the key value being looked up.

Not implemented.

### Use open-refine style reconciliation API

    {
        "sourceType" : "reconcile",
        "sourceId"  : "url",
        "threshold"  : "confidence value threshold"
    }

Not implemented.