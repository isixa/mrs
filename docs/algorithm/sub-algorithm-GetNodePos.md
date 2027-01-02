# Sub-Algorithm GetNodePos

## Pseudocode

> $\mathrm{\textcolor{green}{algorithm}}$ $GetNodePos$ $\textrm{\textcolor{green}{is}}$ <br>
> $\textrm{\textcolor{green}{input:}}$ $schedule \in \mathsf{NodeMatrix}$, $targetNode \in \mathsf{Node}$ <br>
> $\textrm{\textcolor{green}{output:}}$ $(row, column) \in \mathsf{Position}$ <br>
> &emsp; $row \leftarrow 0$ <br>
> &emsp; $\textrm{\textcolor{brown}{while}}$ $\mathrm{true}$ $\textrm{\textcolor{brown}{do}}$ <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{for}}$ $column$ $\textrm{\textcolor{blue}{in}}$ $\left( 0,\dots,\frac{DayCount}{BlockSize} \right)$ $\textrm{\textcolor{blue}{do}}$ <br>
> &emsp; &emsp; &emsp; $\textrm{\textcolor{orange}{if}}$ $targetNode = schedule_{row,column}$ $\textrm{\textcolor{orange}{then}}$ <br>
> &emsp; &emsp; &emsp; &emsp; $\textrm{\textcolor{green}{return}}$ <br>
> &emsp; &emsp; &emsp; $\textrm{\textcolor{orange}{end\ if}}$ <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{end\ for}}$ <br>
> &emsp; &emsp; $row \leftarrow row + 1$ <br>
> &emsp; $\textrm{\textcolor{brown}{end\ while}}$ <br>
> $\textrm{\textcolor{green}{return}}$
