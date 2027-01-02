# Parameters And Intermediates

reference : [docs/algorithm/type-definitions.md](https://github.com/isixa/mrs/blob/main/docs/algorithm/type-definitions.md)

## Parameter Declaration

`ParameterDeclaration-DayCount`

$DayCount \in \mathsf{NaturalNumber}$

`ParameterDeclaration-BlockSize`

$BlockSize \in \mathsf{NaturalNumber}$

`ParameterDeclaration-RepeatIntervals`

$RepeatIntervals \in \mathsf{NaturalTuple}$

`ParameterDeclaration-PullRange`

$PullRange \in \mathsf{NaturalNumber}$

`ParameterDeclaration-EndRange`

$EndRange \in \mathsf{NaturalNumber}$

`ParameterDeclaration-FinalInterval`

$FinalInterval \in \mathsf{NaturalNumber}$

`ParameterDeclaration-ReviewCount`

$ReviewCount \in \mathsf{NaturalNumber}$

## Parameter Condition

`ParameterCondition-DayCount-positive`

$DayCount > 0$

`ParameterCondition-BlockSize-positive`

$BlockSize > 0$

`ParameterCondition-BlockSize-devides-DayCount`

$BlockSize \mid DayCount$

## Intermediate Declaration

`IntermediateDeclaration-ScheduleTable`

$ScheduleTable_{s} \in \mathsf{Schedule} \pod{s \in \left\\{ 1,\dots,7 \right\\}}$

`IntermediateDeclaration-ScheduleHeight`

$ScheduleHeight_{s} \in \mathsf{NaturalNumber} \pod{s \in \left\\{ 1,\dots,7 \right\\}}$
