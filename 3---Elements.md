The element definition is consistent with MADX.

All elements support macro definition, for example
```
@Quadrupole qf L=1.0 K1=0.01 K1S=0.01
```
is equivalent of
```
qf=Quadrupole(;L=1.0,K1=0.01,K1S=0.01,Name="qf")
```

# Dipole
```
SBend(;L,Angle,K1=0.0,E1=0.0,E2=0.0,FInt1=0.0,FInt2=0.0,Name::String="")
RBend(;L,Angle,K1=0.0,E1=0.0,E2=0.0,FInt1=0.0,FInt2=0.0,Name::String="")
```

# Quadrupole and ThinQuad

# Drift

# Marker

# Solenoid

# ThinCrabCavity

# LorentzBoost and RevLorentzBoost

