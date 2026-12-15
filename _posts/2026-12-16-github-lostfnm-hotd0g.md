---
title: "신분증은 진짜인데 가려는 방이 바뀌었다, 경로 문자열 하나가 샌드박스를 통과하는 과정을 따라가 봤다"
date: 2026-12-16 08:39:27 +0900
categories: [Dev, CS]
tags: [sandbox, path-traversal, hmac, ios]
image:
  path: /assets/img/posts/2026-12-16-github-lostfnm-hotd0g.png
  alt: "신분증은 진짜인데 가려는 방이 바뀌었다, 경로 문자열 하나가 샌드박스를 통과하는 과정을 따라가 봤다"
mermaid: true
---

공개된 iOS 샌드박스 탈출 PoC 설명을 읽다가 취약점 두 개가 겹쳐 있는 걸 봤다. 둘 다 신기한 기술이 아니라 "검사를 어디서 하느냐"의 문제다.

> - 샌드박스는 "내 방 밖은 못 본다"는 규칙이고, 그 규칙을 실제로 강제하는 건 경로 문자열을 해석하는 코드다.
> - 서명(HMAC)은 "이 토큰이 발급된 것"만 증명한다. 토큰이 가리키는 곳이 안전하다는 증명이 아니다.
> - 검사 하나가 빠지거나 검사 순서가 틀리면, 나머지 검사가 멀쩡해도 소용없다.

## 샌드박스가 없던 시대

샌드박스 이전의 프로그램은 같은 사용자 권한으로 돌았다. 계산기 앱이 은행 앱의 파일을 읽을 수 있었다는 뜻이다. 둘 다 같은 사용자 소유라서 OS가 막을 근거가 없었다.

그래서 믿음으로 버텼다. "설마 이 프로그램이 남의 파일을 열겠어"가 보안 모델이었다. 앱 스토어처럼 남이 만든 코드를 수십만 개 깔게 되면서 이 가정이 깨졌다.

해법은 앱마다 방을 나누는 거다. 앱은 자기 방 안만 보고, 방 밖이 필요하면 OS한테 "이 파일 하나만 열어 줘"라고 부탁한다. 그러면 OS가 그 파일 하나에 대한 출입증(sandbox extension)을 발급한다.

여기서 의문이 하나 생긴다. 출입증을 위조하면 끝 아니냐는 거다. 그래서 출입증을 만드는 쪽은 토큰에 서명을 붙인다. 오늘 자료에서 이 서명이 나온다. 그리고 서명이 있어도 뚫린 이유가 이 글의 본론이다.

## 그때 방식으로 직접 만들어 보기

자료의 구조를 파이썬 표준 라이브러리로 줄여서 재현했다. 파일 제공자 두 개(iCloud, Photos)가 있고, 토큰 안에 "제공자/항목"이 들어간다. 토큰에는 HMAC 서명이 붙는다. 실제 iOS 코드가 아니라 구조만 흉내 낸 장난감이다.

```python
# Python 3.x, 표준 라이브러리만 사용
import hmac, hashlib
KEY = b"per-app-secret"
def sign(provider, item):
    return hmac.new(KEY, f"{provider}/{item}".encode(), hashlib.sha256).hexdigest()[:12]
def mint(provider, item):
    return f"fp:/{sign(provider, item)}/{provider}/{item}"

FILES = {("iCloud", "a.txt"): "my note", ("Photos", "../../apps/bank.db"): "balance=1234"}

def resolve_checked(tok):
    _, mac, provider, item = tok.split("/", 3)
    if not hmac.compare_digest(mac, sign(provider, item)):
        return "BAD MAC"
    return FILES.get((provider, item), "not found")

def resolve_unchecked(tok):          # 서명 검증이 빠진 경로
    _, mac, provider, item = tok.split("/", 3)
    return FILES.get((provider, item), "not found")

real = mint("iCloud", "a.txt")
forged = real.replace("iCloud/a.txt", "Photos/../../apps/bank.db")
```

진짜 토큰에서 서명은 그대로 두고 제공자와 항목만 바꿨다. 자료 설명대로 "진짜 blob을 유지하고 provider와 item을 갈아끼운" 시나리오다.

직접 돌려보니 이렇게 나왔다.

```text
real  : fp:/d62f61d5b9e0/iCloud/a.txt
forged: fp:/d62f61d5b9e0/Photos/../../apps/bank.db
checked   real='my note'    forged='BAD MAC'
unchecked real='my note'    forged='balance=1234'
```

검증하는 쪽은 위조를 잡고, 안 하는 쪽은 은행 파일을 내준다. 둘 다 정상 토큰에는 똑같이 동작한다. 그래서 테스트로는 이 차이가 안 보인다. 정상 입력만 넣어 보면 두 함수는 구분이 안 된다.

여기서 아픈 지점이 있다.

- 정상 경로 테스트는 전부 통과한다. 검사가 빠진 건 악의적 입력을 넣어야만 드러난다.
- 같은 일을 하는 함수가 두 개 있고 한쪽만 검사한다. 자료에서도 `resolveFilePath`는 접근 권한을 확인하는데 `resolveBookmarkData`는 확인하지 않는다고 한다.
- 서명은 "누가 발급했나"만 답한다. "그 안의 경로가 어디를 가리키나"는 서명과 상관없는 별개 문제다.

## 입력 하나가 통과하는 과정

위조 토큰 하나가 시스템을 지나가는 순서를 그려 보면 이렇다. 자료의 설명을 내 방식으로 줄인 개념도이고, 실제 호출 이름과 다를 수 있다.

읽는 법: 위에서 아래로 시간 순서고, 각 화살표가 한 번의 요청이다. 출입증이 발급되는 지점에 주목하면 된다.

```mermaid
sequenceDiagram
    participant A as "악성 앱"
    participant S as "권한이 느슨한 서비스"
    participant F as "파일 제공자"
    participant K as "커널 샌드박스"
    A->>S: "위조한 북마크 전달"
    S->>S: "접근 권한 확인 없음"
    S->>F: "제공자와 항목 그대로 해석 요청"
    F->>F: "../ 를 걸러내지 못함"
    F->>K: "자기 권한으로 출입증 발급 요청"
    K-->>A: "다른 앱 폴더용 출입증"
```

이 흐름이 무서운 이유가 있다. 마지막에 출입증을 발급하는 쪽은 정상 시스템 서비스라는 점이다. 악성 앱은 직접 뚫은 게 아니다. 권한이 큰 서비스에게 "대신 열어 줘"라고 부탁했을 뿐이다. 이런 구조를 confused deputy, 즉 속은 대리인이라고 부른다.

그럼 왜 경로 문자열을 단순히 막지 않았느냐는 의문이 나온다. 이유는 경로 문자열이 생각보다 지저분해서다. 같은 장소를 가리키는 표기가 아주 많다.

## 경로 검사는 왜 자꾸 뚫리나

경로 검사의 가장 흔한 첫 시도는 "방 경로로 시작하는지 확인"이다. 이걸 직접 돌려 봤다. 사진 폴더 밖의 은행 파일을 읽으려 하는 상황이다.

```python
def serve_naive(item):
    path = os.path.join(photos, item)
    if not path.startswith(photos):      # 문자열 접두사만 비교
        return "DENIED"
    return open(path).read()

def serve_real(item):
    path = os.path.realpath(os.path.join(photos, item))
    if not path.startswith(photos + os.sep):   # 정규화한 뒤 비교
        return "DENIED"
    return open(path).read()
```

처음 돌렸을 때 예상 밖의 결과가 나왔다. 정상 파일인 `cat.jpg`가 `serve_real`에서 DENIED로 나왔다. 코드의 버그가 아니라 macOS의 임시 폴더가 `/var/...`이고 실제 위치는 `/private/var/...`인 심볼릭 링크라서였다. `realpath`는 링크를 풀어 `/private/var`로 바꾸는데, 기준이 되는 `photos`는 안 풀어서 접두사가 안 맞았다.

기준 경로도 `realpath`로 풀고 다시 돌린 결과다.

```text
cat.jpg            naive='meow'             real='meow'
../apps/bank.db    naive='balance=1234'     real='DENIED'
/etc/hosts         naive='DENIED'           real='DENIED'
```

naive 버전은 `../apps/bank.db`를 통과시켰다. 문자열이 `photos/../apps/bank.db`라서 접두사는 맞기 때문이다. 정규화를 안 하면 `..`이 뒤에 숨어 있어도 검사는 눈치채지 못한다.

그리고 내가 만든 "고친 버전"도 처음엔 정상 파일을 막았다. 검사를 고치는 쪽도 이렇게 틀리기 쉽다. 이 점이 이 글에서 제일 건질 만하다고 본다. 자료에서 `fsgetpath`로 inode와 실제 경로를 오가는 것도 같은 맥락이다. 이름이 아니라 실제 대상으로 판단해야 하기 때문이다.

## 그래서 어떻게 진화했나

세대별로 불편과 해법을 정리하면 이렇다. 연도는 흐리게 적었다.

읽는 법: 왼쪽에서 오른쪽으로 갈수록 나중 방식이고, 각 줄이 "이전 방식의 불편에서 나온 해법"이다.

| 시대 | 방식 | 장점 | 한계 |
|---|---|---|---|
| 초창기 | 같은 사용자 권한으로 전부 실행 | 단순하고 앱끼리 자유롭게 연동 | 앱 하나가 뚫리면 전부 뚫림 |
| 2000년대 | 경로 문자열 검사 | 구현이 쉬움 | `..`, 심볼릭 링크, 인코딩 우회 |
| 2000년대 후반 이후 | 앱별 샌드박스와 커널 강제 | 앱 밖 접근을 커널이 막음 | 예외 허용이 늘면 구멍이 됨 |
| 이후 | 파일 하나 단위의 출입증 | 필요한 것만 열어 줌 | 발급해 주는 서비스가 표적이 됨 |

단계마다 구조는 같다. 불편은 "너무 열려 있다"였고, 해법은 "닫고 필요할 때만 열어 준다"였다. 새로 생긴 문제는 "열어 주는 쪽이 새 공격 표면"이라는 점이다.

방의 구조를 그림으로 보면 더 쉽다. 개념도(실제 수치 아님)다. 왼쪽은 이상적인 모양이고, 오른쪽은 대리인 서비스가 구멍이 되는 모양이다.

<svg viewBox="0 0 680 240" xmlns="http://www.w3.org/2000/svg">
<text x="150" y="24" font-size="14" fill="#7a6a58" text-anchor="middle">의도한 구조</text>
<rect x="30" y="40" width="110" height="60" fill="none" stroke="#6b4f3a" stroke-width="2"/>
<text x="85" y="75" font-size="13" fill="#7a6a58" text-anchor="middle">앱 A 방</text>
<rect x="170" y="40" width="110" height="60" fill="none" stroke="#6b4f3a" stroke-width="2"/>
<text x="225" y="75" font-size="13" fill="#7a6a58" text-anchor="middle">앱 B 방</text>
<rect x="30" y="140" width="250" height="50" fill="none" stroke="#c9a37a" stroke-width="2"/>
<text x="155" y="170" font-size="13" fill="#7a6a58" text-anchor="middle">시스템 서비스 (출입증 발급)</text>
<line x1="85" y1="100" x2="85" y2="140" stroke="#a8683a" stroke-width="2"/>
<text x="500" y="24" font-size="14" fill="#7a6a58" text-anchor="middle">실제로 생긴 구조</text>
<rect x="380" y="40" width="110" height="60" fill="none" stroke="#6b4f3a" stroke-width="2"/>
<text x="435" y="75" font-size="13" fill="#7a6a58" text-anchor="middle">악성 앱</text>
<rect x="520" y="40" width="110" height="60" fill="none" stroke="#6b4f3a" stroke-width="2"/>
<text x="575" y="75" font-size="13" fill="#7a6a58" text-anchor="middle">앱 B 방</text>
<rect x="380" y="140" width="250" height="50" fill="none" stroke="#c9a37a" stroke-width="2"/>
<text x="505" y="170" font-size="13" fill="#7a6a58" text-anchor="middle">서비스 (검사 누락)</text>
<line x1="435" y1="100" x2="435" y2="140" stroke="#a8683a" stroke-width="2"/>
<line x1="575" y1="140" x2="575" y2="100" stroke="#a8683a" stroke-width="2" stroke-dasharray="6 4"/>
<text x="340" y="225" font-size="12" fill="#7a6a58" text-anchor="middle">점선이 방 B로 들어가는 출입증 경로</text>
</svg>

## 지금은 어떤가

자료의 PoC는 iOS 15.0부터 27.3 RC까지 영향받는다고 적혀 있다. 제보자는 7월 24일에 신고했는데 다섯 달 동안 반응이 없어서 공개했다고 한다. 내가 이 주장을 검증한 건 아니다. 나는 구조가 맞는지만 장난감으로 확인했다.

여기서 내 판단을 적는다. 이 취약점의 핵심은 기술이 새롭다는 게 아니다. 서명이 있다는 이유로 그 뒤 검사를 생략한 설계가 문제다. 내가 설계한다면 서명 검증과 경로 검증을 하나의 함수로 묶고, 그 함수를 거치지 않고는 출입증을 못 만들게 하겠다. 같은 일을 하는 진입점이 두 개 있으면 한쪽은 반드시 빠진다.

접근 방식은 이렇게 갈린다.

- 검사 함수를 호출자마다 따로 붙이면 빠뜨리기 쉽다. 70개쯤 되는 메서드에 일일이 붙이는 건 특히 그렇다.
- 한 곳에서 일괄 강제(게이트웨이)하면 빠뜨림은 줄지만 그 한 곳이 단일 실패 지점이 된다. 나는 이쪽을 고르겠다. 한 곳은 리뷰라도 집중해서 할 수 있다.
- 경로 문자열을 믿지 않고 열린 파일 핸들 기준으로 판단하면 가장 튼튼하다. 대신 기존 코드를 크게 고쳐야 한다.

제보 방식을 둘러싼 논쟁에는 한 줄만 쓴다. 다섯 달 무응답이 사실이라면 공개 이유는 이해되지만, 댓글 말대로 공개 예정일을 미리 알렸다면 사용자는 덜 다쳤을 것이다. 사용자 입장에서 지금 할 수 있는 건 거의 없고 패치를 기다리는 것뿐이다. 서명이 붙어 있다고 안전한 게 아니라는 건 내 장난감 코드에서도 그대로 확인됐다.

---

*원문: [Researcher releases iOS zero-day after no response from Apple](https://github.com/lostfnm/hotd0g) (via hn)*
