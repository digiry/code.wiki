# 2장 저장소 패턴

## 공부 기록

**test에서 OrderLine 인스턴스 생성 시 에러 해결**

OrderLine에서 unsafe_hash=True로 하여 `__hash__()`를 강제로 만들게 한다.

```python
@dataclass(unsafe_hash=True)
class OrderLine:
    orderid: str
    sku: str
    qty: int
```

`frozen=True`를 유지한다면 `__hash__()`를 직접 재정의한다.

```python
@dataclass(Frozen=True)
class OrderLine:
    orderid: str
    sku: str
    qty: int

    def __hash__(self) -> int:
        hash = "-".join([self.orderid, self.sku, self.qty])
        return hash
```


**session fixture**

SqlAlchemy에서 Sqlite3를 연결하여 db session fixture를 만드는 구문은 이해가 아니라 암기다.

**SqlAlchemy query()**

`query()` 함수는 인자로 매핑된 객체를 받는다.

SQL 구문을 작성하지 않아도 되어 안전한 조회 방법이다.

```python
session.query(model.Batch).filter_by(reference=reference).one()
```

**orm.py에 model.Batch mapping 작업 필요**

p73 TC를 수행하려면 `orm.py`에 `model.Batch` mapping 작업이 필요하다.

**set을 품은 list**

SqlAlchemy에서 SELECT 절로 execute 할 때 결과가 한 개일 경우 간단하게 반환받는 법이다.

```python
samples = [("apple",)]

[[result]] = samples

result == "apples"
```
