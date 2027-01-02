# Stage5 Fix RepeatNodes And Trim

## Algorithm

> $\mathrm{\textcolor{green}{algorithm}}$ $Stage5$ $\textrm{\textcolor{green}{is}}$ <br>
> $\textrm{\textcolor{green}{input:}}$ <br>
> $\textrm{\textcolor{green}{output:}}$ <br>
> &emsp; $S \coloneqq Schedule_{5}$ <br>
> &emsp; $S \leftarrow Schedule_{4}$ <br>
> &emsp; $row_{\in \mathsf{NaturalNumber}} \leftarrow DayCount+ScheduleHeight_{4}-ScheduleHeight_{3}$ <br>
> <br>
> &emsp; $\textrm{\textcolor{brown}{while}}$ $\mathrm{true}$ $\textrm{\textcolor{brown}{do}}$ <br>
> &emsp; &emsp; $findRepeatNodeWithinEndRange_{\in \mathsf{Boolean}} \leftarrow \mathrm{false}$ <br>
> <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{for}}$ $e_{\in \mathsf{NaturalNumber}}$ $\textrm{\textcolor{blue}{in}}$ $\left(0,\dots,EndRange-1\right)$ $\textrm{\textcolor{blue}{do}}$ <br>
> &emsp; &emsp; &emsp; $\textrm{\textcolor{orange}{for}}$ $c_{\in \mathsf{NaturalNumber}}$ $\textrm{\textcolor{orange}{in}}$ $\left(1,\dots,\frac{DayCount}{BlockSize}\right)$ $\textrm{\textcolor{orange}{do}}$ <br>
> &emsp; &emsp; &emsp; &emsp; $\textrm{\textcolor{purple}{if}}$ $S_{row+e,c} \neq \oslash$ $\textrm{\textcolor{purple}{then}}$ <br>
> &emsp; &emsp; &emsp; &emsp; &emsp; $findRepeatNodeWithinEndRange \leftarrow \mathrm{true}$ <br>
> &emsp; &emsp; &emsp; &emsp; &emsp; $S \leftarrow Elevate(S,row+e,c,row)$ <br>
> &emsp; &emsp; &emsp; &emsp; &emsp; $S \leftarrow Shift(S,row,c,0)$ <br>
> &emsp; &emsp; &emsp; &emsp; &emsp; $\textrm{\textcolor{magenta}{for}}$ $otherColumn_{\in \mathsf{NaturalNumber}}$ $\textrm{\textcolor{magenta}{in}}$ $\left(1,\dots,c-1,c+1,\dots,\frac{DayCount}{BlockSize}\right)$ $\textrm{\textcolor{magenta}{do}}$ <br>
> &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; $S \leftarrow Elevate(S,row,otherColumn,row+1)$ <br>
> &emsp; &emsp; &emsp; &emsp; &emsp; $\textrm{\textcolor{magenta}{end\ for}}$ <br>
> &emsp; &emsp; &emsp; &emsp; &emsp; $\textrm{\textcolor{orange}{break}}$ <br>
> &emsp; &emsp; &emsp; &emsp; $\textrm{\textcolor{purple}{end\ if}}$ <br>
> &emsp; &emsp; &emsp; $\textrm{\textcolor{orange}{end\ for}}$ <br>
> <br>
> &emsp; &emsp; &emsp; $\textrm{\textcolor{orange}{if}}$ $findRepeatNodeWithinEndRange$ $\textrm{\textcolor{orange}{then}}$ <br>
> &emsp; &emsp; &emsp; &emsp; $row \leftarrow row+1$ <br>
> &emsp; &emsp; &emsp; &emsp; $\textrm{\textcolor{blue}{break}}$ <br>
> &emsp; &emsp; &emsp; $\textrm{\textcolor{orange}{end\ if}}$ <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{end\ for}}$ <br>
> <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{if}}$ $\neg findRepeatNodeWithinEndRange$ $\textrm{\textcolor{blue}{then}}$ <br>
> &emsp; &emsp; &emsp; $\textrm{\textcolor{brown}{break}}$ <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{end\ if}}$ <br>
> &emsp; $\textrm{\textcolor{brown}{end\ while}}$ <br>
> <br>
> &emsp; $\textrm{\textcolor{brown}{for}}$ $r_{\in \mathsf{NaturalNumber}}$ $\textrm{\textcolor{brown}{in}}$ $\left(row+1,\dots,ScheduleHeight_{4}-1\right)$ $\textrm{\textcolor{brown}{do}}$ <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{for}}$ $c_{\in \mathsf{NaturalNumber}}$ $\textrm{\textcolor{blue}{in}}$ $\left(1,\dots,\frac{DayCount}{BlockSize}\right)$ $\textrm{\textcolor{blue}{do}}$ <br>
> &emsp; &emsp; &emsp; $S_{r,c} \leftarrow \oslash$ <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{end\ for}}$ <br>
> &emsp; $\textrm{\textcolor{brown}{end\ for}}$ <br>
> &emsp; $ScheduleHeight_{5} \leftarrow row$ <br>
> $\textrm{\textcolor{green}{return}}$
