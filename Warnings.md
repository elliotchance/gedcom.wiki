The `warnings` command will show any warnings in the provided GEDCOM file.

Usage
-----

```bash
gedcom warnings myfile.ged
```

Each output line represents a single warning. If your terminal is not wide enough the lines will wrap, but each warning will end in a full stop. An example of a warning will look like:

```
The baptism (9 May 1802) was before the birth (1806) of Eleanor Wherrett (b. 1802, d. 1880).
```

Issues
------

If you notice any mistakes, wish to suggest a new type of warning or have just general feedback, please [open an issue on Github](https://github.com/elliotchance/gedcom/issues).