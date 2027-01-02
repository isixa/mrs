# Sub-Algorithm Shift

## Pseudocode

> $\mathrm{\textcolor{green}{algorithm}}$ $Shift$ $\textrm{\textcolor{green}{is}}$ <br>
> $\textrm{\textcolor{green}{input:}}$ $srcSchedule \in \mathsf{NodeMatrix}$, $row \in \mathsf{NaturalNumber}$, $srcColumn \in \mathsf{NaturalNumber}$, $dstColumn \in \mathsf{NaturalNumber}$ <br>
> $\textrm{\textcolor{green}{output:}}$ $dstSchedule \in \mathsf{NodeMatrix}$ <br>
> &emsp; $S_{\in\mathsf{NodeMatrix}} := dstSchedule$ <br>
> &emsp; $S \leftarrow srcSchedule$ <br>
> <br>
> &emsp; $\textrm{\textcolor{brown}{if}}$ $S_{row,srcColumn} = \oslash$ $\textrm{\textcolor{brown}{then}}$ <br>
> &emsp; &emsp; $\textrm{\textcolor{green}{return}}$ <br>
> &emsp; $\textrm{\textcolor{brown}{end\ if}}$ <br>
> &emsp; $targetNode_{\in \mathsf{Node}} \leftarrow S_{row,srcColumn}$ <br>
> <br>
> &emsp; $S_{row,srcColumn} \leftarrow \oslash$ <br>
> &emsp; $S_{row,dstColumn} \leftarrow targetNode$ <br>
> $\textrm{\textcolor{green}{return}}$
