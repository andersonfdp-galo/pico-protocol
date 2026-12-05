# Agent signature

Every agent message ends with one line:

```
PICO: n/a
PICO: pending
PICO: verified — <evidence: hash, URL, log>
PICO: NO-GO — <reason>
```

`verified` without evidence is invalid.
