# Type Definitions

## Type Definition

`TypeDefinition-NaturalNumber`

$\mathsf{NaturalNumber} := ℕ$

`TypeDefinition-NaturalTuple`

$\mathsf{NaturalTuple} := \bigcup_{n \in ℕ} \mathsf{NaturalNumber}^{n}$

`TypeDefinition-Position`

$\mathsf{Position} := \mathsf{NaturalNumber}^{2}$

`TypeDefinition-Node`

$\mathsf{Node} := \mathsf{NaturalTuple} \cup \left\\{\oslash\right\\} \pod{\oslash \not\in \mathsf{NaturalTuple}}$

`TypeDefinition-Schedule`

$\mathsf{Schedule} := \mathsf{Position} \rightarrow \mathsf{Node}$

`TypeDefinition-Boolean`

$\mathsf{Boolean} := \left\\{ \mathrm{true}, \mathrm{false} \right\\}$
