The `query` command line tool has a query language for GEDCOM files heavily inspired by [jq](https://stedolan.github.io/jq/), in name and syntax.

Usage
-----

The basic syntax of the tool is:

```bash
gedcom query -gedcom file.ged '.Individuals | .Name'
```

You can find the full language documentation in the q package:

https://godoc.org/github.com/elliotchance/gedcom/q