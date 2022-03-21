The linear beam optics is bench-marked with MADX.

# Transfer Matrix
The 6-by-6 transfer matrix is returned by
```
# for an element
M=transferMatrix(element::AbstractElement, beam::AbstractBeam=_beam[])

# for a sequence
M=transferMatrix(element::Sequence, beam::AbstractBeam=_beam[])
```
If not specified, the default global beam is used to calculate the transfer matrix.

```transferMatrixAll``` accepts a sequence, and return a vector of 6-by-6 matrix at the end of every element
```
MS=transferMatrixAll(element::Sequence, beam::AbstractBeam=_beam[])
```

# Edwards-Teng twiss
Once the transfer matrix has been provided, the twiss functions can be calculated by
```
tw=periodicEdwardsTengTwiss(M::Matrix{RealType})
```
or propagated by
```
tw1=twissPropagate(tw0::EdwardsTengTwiss,M::Matrix{RealType})
```
To get all twiss functions along a sequence, please use
```
twissPropagate(tw0::EdwardsTengTwiss,seq::Sequence,beam::AbstractBeam=_beam[])
```

The linear Jacobian matrix from normal space, in which the transfer matrix is a pure rotation,
to the phase space (x,px,y,py,z,pz)
```
V=normalMatrix(tw::EdwardsTengTwiss)
```
The rotation in normal space is then given by $M=VRV^{-1}$

