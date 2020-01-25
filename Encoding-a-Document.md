```go
buf := bytes.NewBufferString("")

encoder := NewEncoder(buf, doc)
err := encoder.Encode()
if err != nil {
  panic(err)
}
```

If you need the GEDCOM data as a string you can simply using fmt.Stringer:

```go
data := document.String()
```