# 1장 도메인 모델링 공부 기록

"도메인 모델링"장을 공부하면서 공부가 필요했던 내용과 인상에 남은 내용을 기록한다.

## 기록들

**ETA**

Estimated Time of Arrival

도착 예상 시각

**dataclasses**

`@dataclass` 데코레이터 아래에서 사용한 `frozen` 인자 의미를 알려고 찾아봤다.

read-only 인스턴스를 흉내내려고 만든 속성이다. 클래스 필드에 할당하려고 하면 예외를 일으킨다.

[dataclasses - python3 doc](https://docs.python.org/3/library/dataclasses.html)

**NamedTuple을 활용하여 Value Object 만들기**

p50에서 값 객체에 수학 연산하는 예제 코드가 나오지만 설명을 빠뜨린 내용이 있어 공부해서 아래에 덧붙인다.

```python
from dataclasses import dataclass
from typing import NamedTuple
from collections import namedtuple

@dataclass(frozen=True)
class Name:
    first_name: str
    surname: str


class Money(NamedTuple):
    currency: str
    value: int

    def __add__(self, rhs):
        new_value = self.value + rhs.value
        return self.currency == rhs.currency and self._make([self.currency, new_value])

Line = namedtuple('Line', ['sku', 'qty'])


def test_equality():
    assert Money("gbp", 10) == Money("gbp", 10)
    assert Name("Harry", "percival") != Name("Bob", "Gregory")
    assert Line("RED-CHAIR", 5) == Line("RED-CHAIR", 5)

fiver = Money("gbp", 5)
tenner = Money("gbp", 10)
five_won = Money("won", 5)

def test_can_money_values_for_the_same_currency():
    assert fiver + fiver == tenner
    assert fiver + five_won != tenner

def test_name_equality():
    assert Name("Harry", "Percival") != Name("Barry", "Percival")


class Person:
    def __init__(self, name: Name):
        self.name = name

def test_barry_is_harry():
    harry = Person(Name("Harry", "Percival"))
    barry = harry

    barry.name = Name("Barry", "Percival")

    assert harry is barry and barry is harry

```

**next() builtin**

p54에서 보여준 코드에서 `next()` 함수가 어떤 값을 반환하는지 몰라 찾아봄.

iterator에서 다음 항목을 반환한다.

[next() builtin doc](https://docs.python.org/3/library/functions.html#next)

```python
>>> values = [3,2,5,1,4]
>>> next(values)
Traceback (most recent call last):
  File "<input>", line 1, in <module>
    next(values)
TypeError: 'list' object is not an iterator
>>> values
[3, 2, 5, 1, 4]
>>> sorted(values)
[1, 2, 3, 4, 5]
>>> batch = (num for num in sorted(values) if num > 3)
>>> batch
<generator object <genexpr> at 0x108855970>
>>> batch[0]
Traceback (most recent call last):
  File "<input>", line 1, in <module>
    batch[0]
TypeError: 'generator' object is not subscriptable
>>> list(batch)
[4, 5]
>>> batch2 = next(num for num in sorted(values) if num > 3)
>>> batch2
4
>>> batch3 = next(num for num in sorted(values) if num > 5)
Traceback (most recent call last):
  File "<input>", line 1, in <module>
    batch3 = next(num for num in sorted(values) if num > 5)
StopIteration
```
