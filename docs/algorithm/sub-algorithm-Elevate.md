# Sub-Algorithm Elevate

## Pseudocode

> $\mathrm{\textcolor{green}{algorithm}}$ $Elevate$ $\textrm{\textcolor{green}{is}}$ <br>
> $\textrm{\textcolor{green}{input:}}$ $srcSchedule \in \mathsf{NodeMatrix}$, $srcRow \in \mathsf{NaturalNumber}$, $column \in \mathsf{NaturalNumber}$, $dstRow \in \mathsf{NaturalNumber}$ <br>
> $\textrm{\textcolor{green}{output:}}$ $dstSchedule \in \mathsf{NodeMatrix}$ <br>
> <br>
> &emsp; $S_{\in\mathsf{NodeMatrix}} := dstSchedule$ <br>
> &emsp; $S \leftarrow srcSchedule$ <br>
> <br>
> &emsp; $\textrm{\textcolor{brown}{if}}$ $S_{srcRow,column} = \oslash$ $\textrm{\textcolor{brown}{then}}$ <br>
> &emsp; &emsp; $\textrm{\textcolor{green}{return}}$ <br>
> &emsp; $\textrm{\textcolor{brown}{end\ if}}$ <br>
> &emsp; $targetNode_{\in \mathsf{Node}} \leftarrow S_{srcRow,column}$ <br>
> <br>
> &emsp; $\textrm{\textcolor{brown}{if}}$ $targetNode_{1} = 0$ $\textrm{\textcolor{brown}{then}}$ <br>
> &emsp; &emsp; $currentDay_{\in \mathsf{NaturalNumber}} \leftarrow targetNode_{2}$ <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{if}}$ $currentDay < DayCount$ $\textrm{\textcolor{blue}{then}}$ <br>
> &emsp; &emsp; &emsp; $nextDayNodePos_{\in \mathsf{Position}} \leftarrow GetNodePos(S,(0,currentDay+1))$ <br>
> &emsp; &emsp; &emsp; $S \leftarrow Elevate(S,nextDayNodePos_{1},nextDayNodePos_{2},nextDayNodePos_{1}+dstRow-srcRow)$ <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{end\ if}}$ <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{if}}$ $BlockSize \mid (currentDay-1)$ $\textrm{\textcolor{blue}{then}}$ <br>
> &emsp; &emsp; &emsp; $currentBlock_{\in \mathsf{NaturalNumber}} \leftarrow \left\lceil \frac{currentDay}{BlockSize} \right\rceil$ <br>
> &emsp; &emsp; &emsp; $firstRepeatNodePos_{\in \mathsf{Position}} \leftarrow GetNodePos(S,(1,currentBlock,1))$ <br>
> &emsp; &emsp; &emsp; $S \leftarrow Elevate(S,firstRepeatNodePos_{1},firstRepeatNodePos_{2},firstRepeatNodePos_{1}+dstRow-srcRow)$ <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{end\ if}}$ <br>
> &emsp; $\textrm{\textcolor{brown}{end\ if}}$ <br>
> <br>
> &emsp; $\textrm{\textcolor{brown}{if}}$ $targetNode_{1} = 1$ $\textrm{\textcolor{brown}{then}}$ <br>
> &emsp; &emsp; $currentRepeatCount_{\in \mathsf{NaturalNumber}} \leftarrow targetNode_{3}$ <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{if}}$ $currentRepeatCount < \left| RepeatIntervals \right|$ $\textrm{\textcolor{blue}{then}}$ <br>
> &emsp; &emsp; &emsp; $nextRepeatNodePos_{\in \mathsf{Position}} \leftarrow GetNodePos(S,(1,targetNode_{2},currentRepeatCount+1))$ <br>
> &emsp; &emsp; &emsp; $S \leftarrow Elevate(S,nextRepeatNodePos_{1},nextRepeatNodePos_{2},nextRepeatNodePos_{1}+dstRow-srcRow)$ <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{end\ if}}$ <br>
> &emsp; $\textrm{\textcolor{brown}{end\ if}}$ <br>
> <br>
> &emsp; $S_{srcRow,column} \leftarrow \oslash$ <br>
> &emsp; $S_{dstRow,column} \leftarrow targetNode$ <br>
> $\textrm{\textcolor{green}{return}}$
