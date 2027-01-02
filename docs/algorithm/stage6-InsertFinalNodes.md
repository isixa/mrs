# Stage6 Insert FinalNodes

## Algorithm

$$
1 \leq f_{\in\mathsf{NaturalNumber}} \leq \frac{DayCount}{BlockSize}
$$

$$
0 \leq h_{\in\mathsf{NaturalNumber}} < ScheduleHeight_{5}
$$

$$
Schedule_{6} =
\begin{cases}
\left( Schedule_{5} \right)_{h,0} & (h,0)
\\
(2,f) & (ScheduleHeight_{5} + FinalInterval + f - 1, 0)
\\
\oslash & otherwise
\end{cases}
$$

$$
ScheduleHeight_{6} = ScheduleHeight_{5} + FinalInterval + \frac{DayCount}{BlockSize}
$$
