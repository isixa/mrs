# Algorithm - Korean

해당 문서는 MRS 알고리즘을 정리한 `docs/algorithm/` 디렉터리와 파라미터를 소개합니다.

또한, REAMDE를 제외한 algorithm 폴더 내의 문서들은 짧은 수식과 의사코드로 이루어져 있으며 그것들을 표현하기 위한 규칙도 설명합니다.

## 디렉터리 개요

MRS 알고리즘은 7개의 파라미터로 하나의 일정을 만드는 알고리즘으로, 함수적으로 동작하는 결정적 알고리즘입니다.

해당 디렉터리의 각 마크다운 파일은 주요 키워드 혹은 하나의 알고리즘을 설명합니다.

`type-definitions.md`

- 알고리즘에서 사용할 타입들을 정의합니다.

`parameters-and-intermediates.md`

- 알고리즘의 파라미터(입력)와 알고리즘이 생성할 주요 중간결과와 최종결과 변수들을 선언합니다.

`stageN-Xxx.md`

- MRS 알고리즘(일정 생성 과정)을 7단계의 알고리즘으로 설명합니다.

`sub-algorithm-Xxx.md`

- 위 stage 알고리즘에서 사용할 서브 알고리즘(함수)을 설명합니다.

## 파라미터 소개

$DayCount$

- **DayCount**는 **Day**의 개수입니다. **Day**는 하나의 암기 요소를 의미합니다.
- 일반적인 단어 암기에서, 각 **Day**는 암기할 단어들의 집합을 의미할 수 있습니다.

$BlockSize$

- **BlockSize**는 한 **Block**의 크기를 의미합니다. **Block**은 **Day**의 묶음을 의미합니다.
- MRS는 반복(repeat)과 복습(review)이 핵심입니다. 이때, 이를 **Day** 별로 수행하면 상대적으로 작은 스케줄이 많이 생기므로 **Block**단위로 묶습니다.

$RepeatIntervals$

- **RepeatIntervals**는 **RepeatInterval**의 튜플입니다. **RepeatInterval**은 각 **Block**의 반복 암기 사이의 간격을 의미합니다.
- 따라서, 각 **Block**을 여러번 반복해 암기하게 됩니다. 이렇게 반복된 **Block**을 **Repeat**라고 부릅니다.

$PullRange$

- **PullRange**는 **Day**를 밀며(지연시키며) **Repeat**를 끌어 올릴 범위입니다.
- MRS에서는 하루의 일정에 **Day**나 **Repeat** 중 하나만 배치합니다. 따라서, 둘 중 하나를 선택할 기준이 필요합니다.

$EndRange$

- **EndRange**는 전체 일정의 끝을 결정할 범위입니다.
- 위의 **RepeatIntervals**에 의해 일정 후반에 빈 공간들이 생깁니다. 어떤 공간이 **EndRange**보다 크거나 같다면 그 뒤의 **Repeat**들을 버립니다.

$FinalInterval$

- **FinalInterval**은 마지막 **Repeat**(혹은 **Day**)와 **Final** 일정 사이의 간격을 의미합니다.
- MRS에서는 일정의 끝에 **Final**이라고 부르는 최종 암기 일정(전체 **Repeat**를 한 번 순서대로 배치한 것)을 넣습니다.

$ReviewCount$

- **ReviewCount**는 **Review**의 개수입니다. **Review**는 **Final**까지 포함하는 전체 일정의 복습을 의미합니다.
- 그저 전체 일정을 복사해서 하루씩 밀어서 배치한 것과 같습니다.

## 표현식

대부분의 수식은 의미 그대로 사용되며, 추가적으로 아래 기호들은 다음과 같은 의미를 가질 수 있습니다.

$:=$

- 정의(Definition), 참조(Reference)

$\in$

- 선언(Declaration)

$\leftarrow$

- 대입(Assignment)

## 의사코드

의사코드에서는 표현식과 더불어 여러 예약어가 등장합니다. 그 의미는 다음과 같습니다.

### algorithm

> $\textrm{\textcolor{green}{algorithm}}$ $Addition$ $\textrm{\textcolor{green}{is}}$ <br>
> $\textrm{\textcolor{green}{input:}}$ $a \in ℕ$, $b \in ℕ$ <br>
> $\textrm{\textcolor{green}{output:}}$ $ret \in ℕ$ <br>
> &emsp; $ret \leftarrow a + b$ <br>
> $\textrm{\textcolor{green}{return}}$

함수(알고리즘)을 정의합니다. 아래는 C언어 구현 예시입니다.
```C
unsigned int Addition(unsigned int a, unsigned int b) {
  unsigned int ret;
  ret = a + b;
  return ret;
}
```

### if

> $\textrm{\textcolor{blue}{if}}$ $divisor = 0$ $\textrm{\textcolor{blue}{then}}$ <br>
> &emsp; $divisor \leftarrow 0.001$ <br>
> $\textrm{\textcolor{blue}{end\ if}}$

분기문입니다. 아래는 C언어 구현 예시입니다.
```C
if (divisor == 0) {
  divisor = 0.001;
}
```

### while

> $\textrm{\textcolor{blue}{while}}$ $isHungry$ $\textrm{\textcolor{blue}{do}}$ <br>
> &emsp; $eatSomething()$ <br>
> &emsp; $\textrm{\textcolor{brown}{if}}$ $\lnot isThirsty$ $\textrm{\textcolor{brown}{then}}$ <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{continue}}$ <br>
> &emsp; $\textrm{\textcolor{brown}{end\ if}}$ <br>
> &emsp; $drinkWater()$ <br>
> $\textrm{\textcolor{blue}{end\ while}}$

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

> $sum_{\in ℕ} \leftarrow 0$ <br>
> $\textrm{\textcolor{blue}{for}}$ $i_{\in ℕ}$ $\textrm{\textcolor{blue}{in}}$ $(1, \dots, 4, 6, \dots, 20)$ $\textrm{\textcolor{blue}{do}}$ <br>
> &emsp; $sum \leftarrow sum + i$ <br>
> &emsp; $\textrm{\textcolor{brown}{if}}$ $sum \geq 20$ $\textrm{\textcolor{brown}{then}}$ <br>
> &emsp; &emsp; $\textrm{\textcolor{blue}{break}}$ <br>
> &emsp; $\textrm{\textcolor{brown}{end\ if}}$ <br>
> $\textrm{\textcolor{blue}{end\ for}}$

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
