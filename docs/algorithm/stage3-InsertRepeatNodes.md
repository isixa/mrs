# Stage3 Insert RepeatNodes

## Algorithm

$$
1 \leq b_{\in\mathsf{NaturalNumber}} \leq \frac{DayCount}{BlockSize}
$$

$$
1 \leq i_{\in\mathsf{NaturalNumber}} \leq \left| RepeatIntervals \right|
$$

$$
Schedule_{3} =
\begin{cases}
(0,d) & (d-1,0)
\\
(1, b, i) & (b \times BlockSize + \sum_{k=1}^{i} RepeatIntervals_{k} + i - 1, b)
\\
\oslash & otherwise
\end{cases}
$$

$$
ScheduleHeight_{3} = DayCount + \sum_{k=1}^{\left| RepeatIntervals \right|}RepeatIntervals_{k} + \left| RepeatIntervals \right|
$$
