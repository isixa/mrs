# Type Definitions

## Type Definition

`TypeDefinition-NaturalNumber`

$\mathsf{NaturalNumber} := ℕ$

`TypeDefinition-NaturalTuple`

$\mathsf{NaturalTuple} := \bigcup_{n \in ℕ} \mathsf{NaturalNumber}^{n}$

`TypeDefinition-Position`

$\mathsf{Position} := \mathsf{NaturalNumber}^{2}$

`TypeDefinition-Node`

$\mathsf{Node} := \mathsf{NaturalTuple}$

`TypeDefinition-NodeMatrix`

$\mathsf{NodeMatrix} := \mathsf{Position} \rightarrow \left[\mathsf{Node} \cup \left\\{\oslash\right\\} \right] \pod{\oslash \not\in \mathsf{NaturalTuple}}$

`TypeDefinition-Boolean`

$\mathsf{Boolean} := \left\\{ \mathrm{true}, \mathrm{false} \right\\}$
