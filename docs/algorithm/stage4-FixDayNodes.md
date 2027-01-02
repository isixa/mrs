# Stage4 Fix DayNodes

## Algorithm

> $\mathrm{\textcolor{green}{algorithm}}$ $Stage4$ $\textrm{\textcolor{green}{is}}$ <br>
> $\textrm{\textcolor{green}{input:}}$ <br>
> $\textrm{\textcolor{green}{output:}}$ <br>
> &emsp; $S := Schedule_{4}$ <br>
> &emsp; $S \leftarrow Schedule_{3}$ <br>
> &emsp; $ScheduleHeight_{4} \leftarrow ScheduleHeight_{3}$ <br>
> &emsp; $row_{\in \mathsf{NaturalNumber}} \leftarrow 0$ <br>
> <br>
> &emsp; $\textrm{\textcolor{brown}{while}}$ $S_{row,0} \neq \oslash$ $\textrm{\textcolor{brown}{do}}$ <br>
> &emsp; &emsp; $findRepeatNodeToPull_{\in \mathsf{Boolean}} \leftarrow \mathrm{false}$ <br>
> <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{for}}$ $p_{\in \mathsf{NaturalNumber}}$ $\textrm{\textcolor{blue}{in}}$ $\left(0,\dots,PullRange-1\right)$ $\textrm{\textcolor{blue}{do}}$ <br>
> &emsp; &emsp; &emsp; $\textrm{\textcolor{orange}{for}}$ $c_{\in \mathsf{NaturalNumber}}$ $\textrm{\textcolor{orange}{in}}$ $\left(1,\dots,\frac{DayCount}{BlockSize}\right)$ $\textrm{\textcolor{orange}{do}}$ <br>
> &emsp; &emsp; &emsp; &emsp; $\textrm{\textcolor{purple}{if}}$ $S_{row+p,c} \neq \oslash$ $\textrm{\textcolor{purple}{then}}$ <br>
> &emsp; &emsp; &emsp; &emsp; &emsp; $findRepeatNodeToPull \leftarrow \mathrm{true}$ <br>
> &emsp; &emsp; &emsp; &emsp; &emsp; $S \leftarrow Elevate(S,row+p,c,row)$ <br>
> &emsp; &emsp; &emsp; &emsp; &emsp; $ScheduleHeight_{4} \leftarrow ScheduleHeight_{4}+1$ <br>
> &emsp; &emsp; &emsp; &emsp; &emsp; $\textrm{\textcolor{magenta}{for}}$ $otherColumn_{\in \mathsf{NaturalNumber}}$ $\textrm{\textcolor{magenta}{in}}$ $\left(0,\dots,c-1,c+1,\dots,\frac{DayCount}{BlockSize}\right)$ $\textrm{\textcolor{magenta}{do}}$ <br>
> &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; $S \leftarrow Elevate(S,row,otherColumn,row+1)$ <br>
> &emsp; &emsp; &emsp; &emsp; &emsp; $\textrm{\textcolor{magenta}{end\ for}}$ <br>
> &emsp; &emsp; &emsp; &emsp; &emsp; $S \leftarrow Shift(S,row,c,0)$ <br>
> &emsp; &emsp; &emsp; &emsp; &emsp; $\textrm{\textcolor{orange}{break}}$ <br>
> &emsp; &emsp; &emsp; &emsp; $\textrm{\textcolor{purple}{end\ if}}$ <br>
> &emsp; &emsp; &emsp; $\textrm{\textcolor{orange}{end\ for}}$ <br>
> <br>
> &emsp; &emsp; &emsp; $\textrm{\textcolor{orange}{if}}$ $findRepeatNodeToPull$ $\textrm{\textcolor{orange}{then}}$ <br>
> &emsp; &emsp; &emsp; &emsp; $row \leftarrow row+1$ <br>
> &emsp; &emsp; &emsp; &emsp; $\textrm{\textcolor{blue}{break}}$ <br>
> &emsp; &emsp; &emsp; $\textrm{\textcolor{orange}{end\ if}}$ <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{end\ for}}$ <br>
> <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{if}}$ $\neg findRepeatNodeToPull$ $\textrm{\textcolor{blue}{then}}$ <br>
> &emsp; &emsp; &emsp; $\textrm{\textcolor{orange}{for}}$ $r_{\in \mathsf{NaturalNumber}}$ $\textrm{\textcolor{orange}{in}}$ $\left(0,\dots,BlockSize-1\right)$ $\textrm{\textcolor{orange}{do}}$ <br>
> &emsp; &emsp; &emsp; &emsp; $\textrm{\textcolor{purple}{for}}$ $c_{\in \mathsf{NaturalNumber}}$ $\textrm{\textcolor{purple}{in}}$ $\left(1,\dots,\frac{DayCount}{BlockSize}\right)$ $\textrm{\textcolor{purple}{do}}$ <br>
> &emsp; &emsp; &emsp; &emsp; &emsp; $S \leftarrow Elevate(S,row+r,c,row+BlockSize)$ <br>
> &emsp; &emsp; &emsp; &emsp; $\textrm{\textcolor{purple}{end\ for}}$ <br>
> &emsp; &emsp; &emsp; $\textrm{\textcolor{orange}{end\ for}}$ <br>
> &emsp; &emsp; &emsp; $row \leftarrow row+BlockSize$ <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{end\ if}}$ <br>
> &emsp; $\textrm{\textcolor{brown}{end\ while}}$ <br>
> $\textrm{\textcolor{green}{return}}$
