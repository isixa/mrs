# Stage6 Insert FinalNodes

## Algorithm

$$
1 \leq f_{\in\mathsf{NaturalNumber}} \leq \frac{DayCount}{BlockSize}
$$

$$
Schedule_{6} =
\begin{cases}
(Schedule_{5})_{h,0} & (h,0) \pod{0 \leq h < ScheduleHeight_{5}}
\\
(2,f) & (ScheduleHeight_{5} + FinalInterval + f - 1, 0)
\\
\oslash & otherwise
\end{cases}
$$

$$
ScheduleHeight_{6} = ScheduleHeight_{5} + FinalInterval + \frac{DayCount}{BlockSize}
$$
