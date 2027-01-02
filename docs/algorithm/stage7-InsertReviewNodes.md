# Stage7 Insert ReviewNodes

## Algorithm

$$
0 \leq r_{\in\mathsf{NaturalNumber}} \leq ReviewCount
$$

$$
0 \leq h_{\in\mathsf{NaturalNumber}} < ScheduleHeight_{6}
$$

$$
Schedule_{7} =
\begin{cases}
\left( Schedule_{6} \right)_{h,0} \smallfrown (r)_{\in\mathsf{NaturalTuple}} & (h + r,r)
\\
\oslash & otherwise
\end{cases}
$$

$$
ScheduleHeight_{7} = ScheduleHeight_{6} + ReviewCount
$$
