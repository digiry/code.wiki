# 3장 막간: 결합과 추상화

## 공부 기록

**mock patch 흉내내기**

dict와 dict에 내장된 `pop()` 함수를 활용한 mock patch 흉내내기

인자로 `"/source"`가 전달되면 `{"sha1": "renamed-file"}` 값을 반환하는 걸 흉내내는 예제

```python
>>> reader = {"/source": {"sha1": "renamed-file"}, "/dest": {"sha1": "original-file"}}
>>> reader.pop
<built-in method pop of dict object at 0x105e3ef80>
>>> patch_fn = reader.pop
>>> patch_fn
<built-in method pop of dict object at 0x105e3ef80>
>>> patch_fn("/source")
{'sha1': 'renamed-file'}

```

**p91,p92 코드 오타**

`chapter_03_abstraction_exercise_kkj` 브랜치에 수정코드 반영함
