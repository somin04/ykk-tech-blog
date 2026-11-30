---
layout: default
title: "좋아요(하트)와 위시리스트: 사용자별 찜 목록은 어떻게 저장될까?"
---

# 좋아요(하트)와 위시리스트: 사용자별 찜 목록은 어떻게 저장될까?

**Category: Explanation**

## Context: 마음에 드는 상품을 다시 찾기 어렵다

영크크 문구상점에서는 상품 목록을 카테고리, 가격, 상태, 거래 장소로 걸러 볼 수 있다. 그런데 여러 상품을 둘러보다 보면 마음에 들었던 상품을 나중에 다시 찾기가 어렵다. 그래서 상품 카드에 **하트(좋아요) 버튼**을 달고, 하트를 누른 상품만 모아 보는 **위시리스트 페이지**를 만들었다.

## Goal: 이 글에서 다루는 것

1. 하트를 누르면 사용자별로 좋아요 상태를 저장하기
2. 상품 목록에 들어왔을 때 내가 누른 하트를 다시 표시하기
3. 좋아요 수를 세어 '찜 많은 순'으로 정렬하기
4. 위시리스트 페이지에서 내가 찜한 상품만 보여주기

## Step 1. 좋아요 데이터 구조 정하기

가장 먼저 정한 것은 Firebase에 좋아요를 어떤 모양으로 저장할지였다. 좋아요는 "누가 어떤 상품을 찜했는가"를 기록하는 데이터이므로, 사용자 아이디 아래에 상품 이름을 두는 구조를 선택했다.

```text
heart
 ├─ user01
 │   ├─ 형광펜 세트: { liked: true }
 │   └─ 스프링 노트: { liked: false }
 └─ user02
     └─ 형광펜 세트: { liked: true }
```

이렇게 하면 `heart/user01`만 읽어도 한 사용자가 찜한 상품을 모두 알 수 있다. 위시리스트 페이지에 꼭 필요한 조회를 한 번에 할 수 있는 구조다.

저장과 조회는 `database.py`의 두 함수가 맡는다.

```python
def set_heart(self, user_id, name, liked):
    self.db.child("heart").child(str(user_id)).child(name).child("liked").set(liked)
    return liked

def get_heart(self, user_id, name):
    result = self.db.child("heart").child(str(user_id)).child(name).child("liked").get()
    if result.val() is None:
        return False
    return result.val()
```

한 번도 누르지 않은 상품은 DB에 값이 없으므로, `None`일 때는 `False`를 돌려주도록 처리했다.

## Step 2. 하트 버튼과 서버 연결하기

하트 상태를 읽고 바꾸는 일은 `/item_like/<상품이름>` 라우트 하나가 담당한다. GET 요청은 현재 상태를 알려주고, POST 요청은 상태를 바꾼다.

```python
@app.route("/item_like/<name>", methods=["GET", "POST"])
def item_like(name):
    user_id = session.get("id")
    if user_id is None:
        return jsonify({"error": "Login required"}), 401
    if request.method == "GET":
        return jsonify({"liked": DB.get_heart(user_id, name)})
    data = request.get_json(silent=True) or {}
    if not isinstance(data.get("liked"), bool):
        return jsonify({"error": "Invalid request"}), 400
    saved = DB.set_heart(user_id, name, data["liked"])
    return jsonify({"liked": saved})
```

이 라우트는 HTML 대신 JSON을 돌려준다. 하트를 누를 때마다 페이지 전체를 새로 불러오면 스크롤 위치와 필터가 초기화되기 때문에, JavaScript가 데이터만 주고받도록 만들었다. 요청 본문의 `liked` 값이 `true`나 `false`가 아니면 400 오류를 돌려줘서 잘못된 값이 DB에 저장되지 않게 했다.

브라우저 쪽에서는 `product_like.js`가 처리한다. 페이지가 열리면 상품 카드마다 GET 요청을 보내 하트 아이콘을 채우거나 비운다.

```javascript
const response = await fetch(`/item_like/${encodeURIComponent(productName)}`);
const data = await response.json();
showLikeState(data.liked);
```

상품 이름에 공백이나 한글이 들어가도 주소가 깨지지 않도록 `encodeURIComponent()`로 감쌌다.

하트를 클릭하면 현재 상태의 반대값을 POST로 보낸다.

```javascript
const nextState = button.dataset.liked !== "true";

const response = await fetch(url, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ liked: nextState })
});

if (response.status === 401) {
    if (confirm("로그인 후 이용할 수 있는 기능입니다.\n로그인하시겠습니까?")) {
        const back = encodeURIComponent(location.pathname + location.search);
        location.href = `/login?redirect=${back}`;
    }
    return;
}
```

로그인하지 않은 사용자가 하트를 누르면 서버가 401을 돌려준다. 이때 확인창을 띄우고, 로그인 후 원래 보던 페이지로 돌아올 수 있도록 현재 주소를 `redirect` 값으로 넘긴다.

![상품 목록의 하트 버튼](./images/explanation2-heart.png)

*그림 1. 상품 목록의 하트 버튼 (찜한 상품은 채워진 하트로 표시)*

## Step 3. 좋아요 수 세기와 '찜 많은 순' 정렬

상품 목록에는 각 상품의 좋아요 수도 표시한다. `get_heart_counts()`는 `heart` 전체를 한 번에 읽은 뒤, `liked`가 `true`인 기록만 상품별로 센다.

```python
def get_heart_counts(self):
    hearts = self.db.child("heart").get().val() or {}
    counts = {}
    for user_hearts in hearts.values():
        if not isinstance(user_hearts, dict):
            continue
        for name, info in user_hearts.items():
            if isinstance(info, dict) and info.get("liked") is True:
                counts[name] = counts.get(name, 0) + 1
    return counts
```

처음에는 pyrebase의 `each()` 메서드로 반복했는데, 좋아요 기록이 하나라도 생기면 `AttributeError`가 나서 상품 목록 전체가 500 오류로 열리지 않았다. `.val()`로 받은 딕셔너리를 직접 순회하도록 바꿔 문제를 해결했다.

계산한 개수는 상품마다 `like_count`로 붙이고, 정렬 기준이 `wishlist`이면 이 값으로 내림차순 정렬한다.

```python
if sort_type == "wishlist":
    filtered_products.sort(key=lambda product: product["like_count"], reverse=True)
```

## Step 4. 위시리스트 페이지

위시리스트 페이지(`/wishlist`)는 로그인한 사용자가 하트를 누른 상품만 보여준다. 상품을 하나씩 DB에 물어보면 상품 수만큼 요청이 생기므로, 상품 전체를 한 번 읽은 뒤 필터링하는 방식을 사용했다.

```python
hearts = self.db.child("heart").child(str(user_id)).get().val() or {}
liked_names = [
    name for name, info in hearts.items()
    if isinstance(info, dict) and info.get("liked") is True
]

records = self.db.child("item").get().val() or {}
for name in sorted(liked_names):
    item = records.get(name)
    if not isinstance(item, dict):
        continue  # 하트는 있는데 삭제된 상품은 건너뜀
```

하트를 눌러 둔 상품이 나중에 삭제될 수도 있다. 이 경우 `records`에 상품이 없으므로 건너뛰어 빈 카드가 표시되지 않게 했다. 또 상품을 삭제할 때 그 상품의 좋아요 기록도 함께 지워서, 같은 이름으로 다시 등록된 상품에 이전 좋아요 수가 섞이지 않게 했다.

위시리스트도 상품 목록과 마찬가지로 한 페이지에 6개씩 보여주고, `?page=` 값이 범위를 벗어나면 1페이지나 마지막 페이지로 조정한다.

## Result

![위시리스트 화면](./images/explanation2-wishlist.png)

*그림 2. 하트를 누른 상품만 모아 보여주는 위시리스트 페이지*

![Firebase에 저장된 heart 데이터](./images/explanation2-firebase.png)

*그림 3. Firebase에 사용자별로 저장된 좋아요 데이터*

하트 상태가 사용자별로 DB에 저장되므로 로그아웃했다가 다시 로그인해도 찜 목록이 그대로 남는다. 다른 기기에서 접속해도 같은 위시리스트를 볼 수 있다.

## What I learned

- **조회 방식을 먼저 생각하고 데이터 구조를 정해야 한다.** "내가 찜한 상품"을 자주 조회하므로 사용자 아이디를 상위 키로 두었고, 덕분에 위시리스트를 한 번의 조회로 만들 수 있었다.
- **JSON API와 `fetch()`를 쓰면 화면이 끊기지 않는다.** 하트를 누를 때 페이지를 새로 불러오지 않아 필터와 정렬 상태가 유지됐다.
- **데이터가 사라지는 경우까지 고려해야 한다.** 삭제된 상품, 아직 누르지 않은 하트처럼 값이 없는 상황을 처리하지 않으면 오류가 나거나 빈 화면이 생긴다.

## References

- [Flask 공식 문서 - JSON Support (jsonify)](https://flask.palletsprojects.com/en/stable/api/#flask.json.jsonify)
- [Firebase Realtime Database - Structure Your Database](https://firebase.google.com/docs/database/web/structure-data)
- [Pyrebase GitHub](https://github.com/thisbejim/Pyrebase)
- [MDN - Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [MDN - encodeURIComponent()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent)
- [영크크 팀 프로젝트 GitHub Repository](https://github.com/nyamic/2026_osp_project_YKK)
