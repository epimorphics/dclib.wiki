_Note: these pages are design outlines, only a small subset may be implemented._

Current design expresses the templates in JSON.

Templates can be built out of other templates. This provides both reuse and structuring of optional processing.

## Template types

### Common

All template types allow basic metadata:

    {
        "name" : "t1",
        "description" : "I am a template"
    }

### Composite

    {
        required: [...],
        optional: [...]
    }

If a required template doesn't match the row then that's an error. The entries in the list can be nested template objects or strings which refer to the table to known templates (see [[Processing model]]).
        
