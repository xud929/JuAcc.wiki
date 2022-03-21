Most functions require a beam argument. To facilitate call, a default beam is defined as

```
const _beam=(Beam(E0=RealType(275.0),m0=RealType(0.93827208816)) |> Ref)
```

The global default beam can be viewed by
```
showDefaultBeam()
```

and reset by
```
setDefaultBeam(;E0, m0)
```