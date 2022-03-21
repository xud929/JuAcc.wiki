The Sequence struct just wraps an array of Accelerator Elements. A lot of functions are defined to make it easier to use.

```getIndexByName(seq::Sequence,name::String)``` and ```getIndexByClass(seq::Sequence,cls::Type{U}) where {U<:AbstractElement}``` return an array of element index.