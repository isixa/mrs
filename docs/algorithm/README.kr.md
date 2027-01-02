# Algorithm - Korean

해당 문서는 MRS 알고리즘과 파라미터의 개요를 설명합니다.

또한, REAMDE를 제외한 algorithm 폴더 내의 문서들은 짧은 수식과 의사코드로 이루어져 있으며 그것들을 표현하기 위한 규칙도 설명합니다.

## 개요

MRS 알고리즘은 7개의 파라미터로 하나의 일정을 만드는 알고리즘입니다.

## 파라미터

$D$

&emsp; **DayCount**는 **Day**의 개수입니다. **Day**는 하나의 암기 요소를 의미합니다.

&emsp; 일반적인 단어 암기에서, 각 **Day**는 암기할 단어들의 집합을 의미할 수 있습니다.

$B$

&emsp; **BlockSize**는 하나의 **Block** 크기를 의미합니다. **Block**은 **Day**의 묶음을 의미합니다.

&emsp; **Day**를 **Block**으로 묶는 이유는, 각 **Day** 별로 반복(repeat)이나 복습(review)을 수행하면 너무 많은 일정이 필요하기 때문입니다.

$I$

&emsp; **RepeatIntervals**는 **RepeatInterval**의 튜플입니다. **RepeatInterval**은 각 **Block**의 반복 암기 사이의 간격을 의미합니다.

&emsp; 따라서, 각 **Block**을 여러번 반복해 암기하게 됩니다. 이렇게 반복된 **Block**을 **Repeat**라고 부릅니다.

$P$

&emsp; **PullRange**는 **Day**를 밀며(지연시키며) **Repeat**를 끌어 올릴 범위입니다.

&emsp; MRS에서는 하루의 일정에 **Day**나 **Repeat** 중 하나만 배치합니다. 따라서, 둘 중 하나를 선택할 기준이 필요합니다.

$E$

&emsp; **EndRange**는 전체 일정의 끝을 결정할 범위입니다.

&emsp; 위의 **RepeatIntervals**에 의해 일정 중간에 빈 공간들이 생깁니다. 어떤 공간이 **EndRange**보다 크거나 같다면 일정의 끝을 의미합니다.

$F$

&emsp; **FinalInterval**은 마지막 **Repeat**(혹은 **Day**)와 **Final** 일정 사이의 간격을 의미합니다.

&emsp; MRS에서는 일정의 끝에 **Final**이라고 부르는 최종 암기 일정(전체 **Repeat**를 한 번 순서대로 배치한 것)을 넣습니다.

$R$

&emsp; **ReviewCount**는 **Review**의 개수입니다. **Review**는 **Final**까지 포함하는 전체 일정의 복습을 의미합니다.

&emsp; 그저 전체 일정을 복사해서 하루씩 밀어서 배치한 것과 같습니다.

## 표현식

대부분의 수식은 의미 그대로 사용되며, 추가적으로 아래 기호들은 다음과 같은 의미를 가질 수 있습니다.

$:=$

&emsp; 정의(Definition), 참조(Reference)

$\in$

&emsp; 선언(Declaration)

$\leftarrow$

&emsp; 대입(Assignment)

## 의사코드

의사코드에서는 표현식과 더불어 여러 예약어가 등장합니다. 그 의미는 다음과 같습니다.

### algorithm

$\textrm{\textcolor{green}{algorithm}}$ $Addition$ $\textrm{\textcolor{green}{is}}$ <br>
$\textrm{\textcolor{green}{input:}}$ $a \in ℕ$, $b \in ℕ$ <br>
$\textrm{\textcolor{green}{output:}}$ $ret \in ℕ$ <br>
&emsp; $ret \leftarrow a + b$ <br>
$\textrm{\textcolor{green}{return}}$

함수(알고리즘)을 정의합니다. 아래는 C언어 구현 예시입니다.
```C
unsigned int Addition(unsigned int a, unsigned int b) {
  unsigned int ret;
  ret = a + b;
  return ret;
}
```

### if

$\textrm{\textcolor{blue}{if}}$ $divisor = 0$ $\textrm{\textcolor{blue}{then}}$ <br>
&emsp; $divisor \leftarrow 0.001$ <br>
$\textrm{\textcolor{blue}{end\ if}}$

분기문입니다. 아래는 C언어 구현 예시입니다.
```C
if (divisor == 0) {
  divisor = 0.001;
}
```

### while

$\textrm{\textcolor{blue}{while}}$ $isHungry$ $\textrm{\textcolor{blue}{do}}$ <br>
&emsp; $eatSomething()$ <br>
&emsp; $\textrm{\textcolor{brown}{if}}$ $\lnot isThirsty$ $\textrm{\textcolor{brown}{then}}$ <br>
&emsp; &emsp; $\textrm{\textcolor{blue}{continue}}$ <br>
&emsp; $\textrm{\textcolor{brown}{end\ if}}$ <br>
&emsp; $drinkWater()$ <br>
$\textrm{\textcolor{blue}{end\ while}}$

while 반복문입니다. 아래는 C언어 구현 예시입니다.
``` C
while (isHungry) {
  eatSomething();
  if (!isThirsty) {
    continue;
  }
  drinkWater();
}
```

### for

$sum_{\in ℕ} \leftarrow 0$ <br>
$\textrm{\textcolor{blue}{for}}$ $i_{\in ℕ}$ $\textrm{\textcolor{blue}{in}}$ $(1, \dots, 4, 6, \dots, 20)$ $\textrm{\textcolor{blue}{do}}$ <br>
&emsp; $sum \leftarrow sum + i$ <br>
&emsp; $\textrm{\textcolor{brown}{if}}$ $sum \geq 20$ $\textrm{\textcolor{brown}{then}}$ <br>
&emsp; &emsp; $\textrm{\textcolor{blue}{break}}$ <br>
&emsp; $\textrm{\textcolor{brown}{end\ if}}$ <br>
$\textrm{\textcolor{blue}{end\ for}}$

for 반복문입니다. 반복 범위는 튜플(tuple)로 주어지므로 순서를 가집니다. 아래는 C언어 구현 예시입니다.
``` C
unsigned int sum = 0;
for (unsigned int i = 1; i <= 20; ++i) {
  if (i == 5) continue;
  sum = sum + i;
  if (sum >= 20) {
    break;
  }
}
```
