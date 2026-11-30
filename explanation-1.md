---
layout: default
title: "무료나눔 기능: 등록부터 '나눔받기' 신청까지 어떻게 동작할까?"
---

# 무료나눔 기능: 등록부터 '나눔받기' 신청까지 어떻게 동작할까?

**Category: Explanation**

## Context: 팔기 애매한 문구류를 위한 공간

영크크 팀 프로젝트는 교내에서 문구류를 사고파는 중고거래 웹사이트다. 개발을 진행하면서, 돈을 받고 팔기에는 애매한 물건이 많다는 의견이 나왔다. 몇 장 남은 스티커, 반쯤 쓴 노트, 여러 개 생긴 볼펜처럼 가격을 매기기 어려운 물건들이다. 그래서 일반 상품 판매와 별도로 **무료나눔** 메뉴를 만들었다.

무료나눔은 일반 판매와 두 가지가 다르다. 하나는 가격 대신 **나눔 장소·날짜·시간**을 입력한다는 점이고, 다른 하나는 물건 하나를 한 사람이 사는 구조가 아니라 **수량만큼 여러 사람이 신청**할 수 있다는 점이다.

## Goal: 이 글에서 다루는 것

이 글에서는 무료나눔 기능이 동작하는 흐름을 처음부터 끝까지 따라가 본다.

1. 나눔 물품 등록: 폼 입력 → Flask 검증 → Firebase 저장
2. 나눔 상세 페이지: 남은 수량과 버튼 상태 계산
3. '나눔받기' 신청: 버튼 클릭 → 서버 검사 → 신청자 저장

## Step 1. 나눔 물품 등록하기

등록 화면은 사진, 물품명, 상태(상·중·하), 나눔 장소, 날짜, 시간, 수량, 설명을 입력받는다. 사진 파일도 함께 보내야 하므로 폼에 `enctype="multipart/form-data"`를 지정했다.

![무료나눔 등록 화면](./images/explanation1-register.png)

*그림 1. 무료나눔 등록 화면*

폼을 제출하면 `/submit_free_post` 라우트가 요청을 받는다. 먼저 로그인한 사용자인지 확인하고, 작성자 아이디는 사용자가 입력한 값이 아닌 **세션에 저장된 로그인 아이디**로 정한다. 사용자가 다른 사람 이름으로 글을 올릴 수 없게 하기 위해서다.

```python
writer_id = session.get("id")
if writer_id is None:
    return LOGIN_REQUIRED_MESSAGE, 401

data = request.form.to_dict()
data["writerId"] = writer_id
image_files = request.files.getlist("freeImage")
```

`request.form.to_dict()`는 일반 입력값을 딕셔너리로 바꾸고, `request.files.getlist()`는 여러 장의 사진을 리스트로 가져온다. 무료나눔은 사진을 여러 장 올릴 수 있어서 `get()` 대신 `getlist()`를 사용했다.

그다음에는 입력값을 검사한다. 빈 칸이 있는지, 상태 값이 `high`, `middle`, `low` 중 하나인지, 수량이 1 이상의 숫자인지, 이미지 확장자가 허용된 형식인지 차례로 확인한다.

```python
if not product_quantity.isdigit() or int(product_quantity) < 1:
    return """
    <script>
        alert("수량은 1개 이상 입력해주세요.");
        history.back();
    </script>
    """
```

화면의 JavaScript에서도 입력값을 검사하지만, 서버에서 한 번 더 확인해야 한다. 브라우저 쪽 검사는 개발자 도구로 쉽게 우회할 수 있기 때문이다.

검사를 통과하면 사진을 `uuid`로 만든 겹치지 않는 이름으로 저장하고, `DB.insert_free()`로 Firebase에 기록한다.

```python
self.db.child("giveaway").push(free_info)
```

`push()`는 Firebase가 자동으로 고유한 키를 만들어 그 아래에 데이터를 저장한다. 상품명이 같은 나눔 글이 여러 개 올라와도 서로 덮어쓰지 않는다.

## Step 2. 상세 페이지에서 남은 수량 계산하기

목록에서 나눔 글을 누르면 `/giveaways/detail?free_key=...` 주소로 이동한다. 상세 라우트는 DB에서 글을 읽은 뒤 화면에 필요한 값 세 가지를 계산한다.

```python
user_id = session.get("id")
is_owner = bool(user_id) and user_id == free.get("writer_id")
applied = bool(user_id) and user_id in free["applicants"]
remaining = max(free["product_quantity"] - len(free["applicants"]), 0)
```

- `is_owner`: 지금 보는 사람이 글 작성자인지
- `applied`: 이미 나눔을 신청했는지
- `remaining`: 전체 수량에서 신청자 수를 뺀 남은 수량

템플릿은 이 값에 따라 버튼을 다르게 보여준다. 작성자 본인에게는 '나눔받기' 대신 '삭제하기' 버튼이 보이고, 이미 신청한 사람에게는 '신청완료', 수량이 다 떨어지면 '나눔마감'이 비활성화된 상태로 표시된다.

{% raw %}
```html
<button type="button" class="btn btn--primary" id="shareBtn"
        data-apply-url="{{ url_for('apply_free', free_key=free.key) }}"
        {% if applied or remaining <= 0 %}disabled{% endif %}>
  {% if applied %}신청완료{% elif remaining <= 0 %}나눔마감{% else %}나눔받기{% endif %}
</button>
```
{% endraw %}

![무료나눔 상세 화면](./images/explanation1-detail.png)

*그림 2. 남은 수량과 '나눔받기' 버튼이 표시된 상세 화면*

## Step 3. '나눔받기' 신청 저장하기

처음에는 '나눔받기' 버튼을 눌러도 알림창만 뜨고 아무것도 저장되지 않았다. 새로고침하면 다시 신청할 수 있었고, 남은 수량도 줄지 않았다. 그래서 신청 정보를 DB에 저장하도록 바꿨다.

버튼을 누르면 JavaScript가 `fetch()`로 서버에 POST 요청을 보낸다. 페이지 전체를 다시 보내는 폼 제출 대신 `fetch()`를 쓰면, 서버의 응답 결과에 따라 상황에 맞는 안내 문구를 띄울 수 있다.

```javascript
const res = await fetch(shareButton.dataset.applyUrl, { method: "POST" });
const data = await res.json().catch(() => ({}));

if (res.ok) {
    alert("나눔 신청이 완료되었습니다!");
    location.reload(); // 남은 수량과 버튼 상태 갱신
}
```

서버에서는 `DB.apply_free()`가 신청 가능 여부를 순서대로 검사한다.

```python
def apply_free(self, key, user_id):
    item = self.db.child("giveaway").child(key).get().val()
    if not isinstance(item, dict):
        return "not_found"
    if item.get("writerId") == user_id:
        return "owner"
    applicants = item.get("applicants") or {}
    if user_id in applicants:
        return "already"
    quantity = int(item.get("productQuantity", 0) or 0)
    if len(applicants) >= quantity:
        return "closed"
    self.db.child("giveaway").child(key).child("applicants").child(user_id).set(
        datetime.now().strftime("%Y-%m-%d %H:%M"))
    return "ok"
```

검사 순서는 글이 존재하는지 → 작성자 본인이 아닌지 → 이미 신청하지 않았는지 → 수량이 남았는지이다. 모두 통과하면 `giveaway/{글 키}/applicants/{사용자 아이디}` 위치에 신청 시각을 저장한다.

신청자를 리스트가 아니라 **사용자 아이디를 키로 쓰는 딕셔너리**로 저장한 이유는 두 가지다. 같은 사람이 두 번 신청해도 같은 키에 덮어써지므로 중복이 생기지 않고, `user_id in applicants`로 신청 여부를 바로 확인할 수 있다.

```text
giveaway
 └─ -Nx3k...(자동 생성 키)
     ├─ productName: "형광펜 세트"
     ├─ productQuantity: 3
     └─ applicants
         ├─ user01: "2026-11-28 14:20"
         └─ user02: "2026-11-28 15:02"
```

라우트는 검사 결과를 HTTP 상태 코드로 바꿔 응답한다.

```python
status = {"ok": 200, "not_found": 404, "owner": 403, "already": 409, "closed": 409}[result]
return jsonify({"result": result}), status
```

JavaScript는 이 상태 코드와 `result` 값을 보고 "본인이 등록한 나눔은 신청할 수 없습니다", "이미 신청한 나눔입니다", "수량이 모두 소진되어 나눔이 마감되었습니다" 같은 안내를 보여준다.

## Result

![나눔 신청 완료 화면](./images/explanation1-applied.png)

*그림 3. 신청 후 버튼이 '신청완료'로 바뀌고 남은 수량이 줄어든 화면*

이제 신청 정보가 Firebase에 저장되므로 새로고침하거나 다른 기기에서 접속해도 신청 상태가 유지된다. 남은 수량은 신청자 수에 맞춰 자동으로 줄고, 0이 되면 '나눔마감'으로 바뀐다.

![Firebase에 저장된 신청자](./images/explanation1-firebase.png)

*그림 4. Firebase Realtime Database에 저장된 나눔 글 (applicants 아래에 신청자가 저장된다)*

## What I learned

- **화면에서 버튼을 막는 것만으로는 부족하다.** 비활성화된 버튼도 개발자 도구로 다시 누를 수 있다. 작성자 본인 신청, 중복 신청, 수량 초과는 반드시 서버에서 다시 검사해야 한다.
- **데이터 구조가 코드를 단순하게 만든다.** 신청자를 아이디 키로 저장하니 중복 확인과 개수 계산이 한 줄로 끝났다.
- **상태 코드를 구분하면 사용자 안내가 쉬워진다.** 실패 이유마다 다른 코드를 돌려주니, 프론트엔드에서 상황에 맞는 메시지를 보여줄 수 있었다.

## References

- [Flask 공식 문서 - The Request Object](https://flask.palletsprojects.com/en/stable/api/#flask.Request)
- [Firebase Realtime Database - Structure Your Database](https://firebase.google.com/docs/database/web/structure-data)
- [MDN - Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [MDN - HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [영크크 팀 프로젝트 GitHub Repository](https://github.com/nyamic/2026_osp_project_YKK)
