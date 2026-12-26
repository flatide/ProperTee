# ProperTee 언어 명세 v0.48.0

## 개요

ProperTee는 호스트 애플리케이션에 내장하기 위해 설계된 작고 안전한 스크립팅 언어입니다. 스레드 순수성 모델을 갖춘 협력적 멀티스레딩을 지원하며 — 스레드는 공유 상태를 변경할 수 없어 설계적으로 데이터 경합이 제거됩니다. 락도, 공유 가변 상태도, 검사해야 할 null도 없습니다.

## 값과 타입

ProperTee에는 6가지 타입이 있습니다:

| 타입 | 예시 | 비고 |
|---|---|---|
| 숫자 (정수) | `0`, `42`, `-7` | 정수 |
| 숫자 (소수) | `3.14`, `0.5` | 부동소수점 |
| 문자열 | `"hello"`, `"it's \"quoted\""` | 큰따옴표, `\"`로 내부 따옴표 표현 |
| 불리언 | `true`, `false` | |
| 배열 | `[1, 2, 3]`, `[]` | 순서 있음, 1-기반 인덱싱, 이종 타입 허용 |
| 객체 | `{"name": "Alice", "age": 30}`, `{}`, `null` | 순서 있는 키-값 쌍, 문자열 키. `null`은 빈 객체를 JSON이 쓰는 방식으로 적은 것입니다([아래](#null은-빈-객체입니다)) |

빈 객체 `{}`가 언어의 "값 없음"입니다: 생략된 인자는 `{}`이고, `return` 없는 함수는 `{}`를 반환합니다.

### `null`은 빈 객체입니다

`null`은 따로 있는 타입이 아닙니다. 빈 객체 `{}`를 JSON이 "값 없음"을 쓰는 방식으로 적은
것입니다(스펙 v0.41.0; v0.8.0부터는 일곱 번째 타입이었습니다). 스크립트는 `null`인지 검사하지
않습니다: `{}`에서 되는 것은 `null`에서도 되고, 결과도 같습니다.

```
a = null
a == {}                 // true
TYPE_OF(a)              // "object"
LEN(a)                  // 0
KEYS(a)                 // []
HAS_KEY(a, "name")      // false
loop k, v in a do       // 한 번도 돌지 않음
    PRINT(k, v)
end
a.name = "Alice"        // a는 { "name": 'Alice' }
```

둘은 밖으로 쓰일 때만 다릅니다. `PRINT`, `TO_STRING`, 문자열 연결은 `null`이라고 쓰고,
`JSON_FORMAT`과 `WRITE_JSON_FILE`도 그렇습니다; `{}`는 `{}`로 씁니다. JSON은 둘을 구분하므로,
JSON에서 읽어 다시 쓴 데이터는 같은 글이 됩니다. 멤버를 하나씩 옮겨도 그렇습니다:

```
data = JSON_PARSE("{\"manager\": null, \"tags\": {}}") otherwise {}
copy = {}
loop k, v in data do
    copy.$k = v
end
PRINT(JSON_FORMAT(copy))    // {"manager":null,"tags":{}}
```

- **표기는 값을 따라갑니다.** 대입하고, 함수에 넘기고, 반환하고, 배열이나 객체에 넣었다가 다시
  읽어도 `null`입니다.
- **멤버를 쓰면 보통 객체가 됩니다.** 위의 `a.name = "Alice"` 뒤에 `a`는 여느 객체와 같고,
  `null`인 구석이 없습니다.
- **언어가 만드는 것은 `{}`입니다.** 생략된 인자, bare `return`, `return` 없는 함수, 내장 함수가
  만드는 객체 — `MERGE(null, null)`, `REMOVE_KEY(null, "k")` — 는 `{}`입니다. 이것이 **암묵적
  null 없음** 규칙입니다: `null`은 `null` 리터럴이나 데이터 — `JSON_PARSE`, `READ_JSON_FILE`,
  호스트가 준 값 — 로만 프로그램에 들어옵니다.
- **`{}`에서 실패하는 것은 `null`에서도 같은 메시지로 실패합니다**: 조건
  (`Condition requires a boolean value. Got object`), 산술, 없는 멤버 읽기, 배열이 필요한 함수.

둘 중 어느 쪽인지 꼭 알아야 하는 스크립트는 값이 어떻게 쓰이는지를 묻습니다:
`JSON_FORMAT(v) == "null"`.

### 숫자 표현

- 정수와 소수 모두 "숫자"이지만 내부적으로 다르게 저장됩니다
- 정수는 −9,007,199,254,740,991부터 9,007,199,254,740,991까지이며 항상 정확합니다. 이 범위를
  벗어나는 정수 산술은 에러입니다([정수 범위](#정수-범위-스펙-v0130-v0330에서-확대))
- 정수 결과를 만드는 산술은 소수점 없이 표시: `10 / 2`는 `5`로 표시
- 나눗셈은 항상 내부적으로 소수를 생성: `7 / 2` → `3.5`
- 다른 연산의 정수 결과도 정수로 표시: `1.0 + 2.0` → `3`
- 수는 항상 유한합니다(스펙 v0.36.0). 결과가 표현할 수 없을 만큼 큰 소수 산술은 런타임 에러
  `Number overflow: the result is too large to represent`입니다. 정수 범위를 벗어나는 정수 산술,
  0으로 나누기와 같습니다: `TO_NUMBER("1e308") * 10`은 스크립트를 멈춥니다. 가장 큰 소수는 약
  1.8 × 10³⁰⁸(`1.7976931348623157e+308`)입니다. `Infinity`와 `NaN`은 없습니다: 글자가 이 수들로
  바뀌지 않고 — `TO_NUMBER`, `JSON_PARSE`, `READ_JSON_FILE`은 `1e999`처럼 표현할 수 없을 만큼 큰
  수를 거부합니다 — 이런 수가 든 호스트 값은 들어오는 곳에서 거부됩니다([수와 JSON](#수와-json)).

#### 정수·소수 구분은 명목적 (스펙 v0.14.0)

숫자가 **정수**인지 **소수**인지는 *값이 생산되는 지점*에서 — 연산의 구조로 — 고정되며, 런타임 값이
우연히 정합(whole)인지와는 무관합니다. 정합 값에 도달한 소수(`1.5 + 1.5`)는 소수로 남고, 다시 정수로
돌아가지 않습니다.

- **정수**의 출처: 정수 리터럴; 정수끼리의 `+`, `-`, `*`, `%`, 단항 `-`(`+`, `-`, `*`는 아래 절의
  오버플로 검사 대상);
  정수를 내는 빌트인(`LEN`, `digits` 없는 `FLOOR`·`CEIL`·`ROUND`·`TRUNC`, 정수에 대한 `ABS` 등).
- **소수**의 출처: 소수 리터럴(`3.0`처럼 정합이어도); 모든 `/`; 소수 피연산자가 있는 모든 연산
  (`2 + 3.0` → 소수 `5`); 소수를 내는 빌트인(`RANDOM`, `digits`를 준 `FLOOR`·`CEIL`·`ROUND`·`TRUNC`,
  …); 그리고 텍스트에 소수점이나 지수가 있는
  데이터 — `.`, `e`, `E`를 포함하는 토큰이나 정수 범위 밖 정수 표기에 대한
  `JSON_PARSE`/`TO_NUMBER`.

이 구분이 관측되는 곳은 **정수 오버플로 규칙**(다음 절)과 **극단 크기의 표시**(§출력 형식)뿐입니다:
어떤 식이 오버플로할 수 *있는지*는 데이터가 아니라 식의 구조로 결정되므로,
`2.0 * 4503599627370496`은 평범한 소수 `9007199254740992`이고 `2 * 4503599627370496`(둘 다 정수)은
오버플로합니다. 그 외 모든 곳에서 둘은
동일하게 취급됩니다 — `TYPE_OF`는 둘 다 `"number"`, `2 == 2.0`은 `true`, 정합 값의 표시는 어느
쪽이든 같습니다. **정수가 필요한 자리**(인덱싱, 동적 키, 정수 인자 빌트인)에서는 정합 소수가 강제
변환으로 허용되고, 비정합 소수는 종전대로 에러입니다.

#### 정수 범위 (스펙 v0.13.0, v0.33.0에서 확대)

정수는 **−9,007,199,254,740,991부터 9,007,199,254,740,991까지**입니다 — ±(2⁵³ − 1), 약 9천조.
바이트로 8 PiB까지의 파일 크기, 앞으로 28만 5천 년 동안의 에포크 밀리초 시각, 센트 단위 금액을 담을
수 있습니다. 이 범위의 정수는 모두 정확하고 소수로 바꿔도 정확하며, JSON을 읽는 프로그램들이 똑같이
읽는 범위(RFC 8259 §6)이므로 스크립트가 쓴 정수는 어디서 읽어도 같은 값입니다. (v0.32.0까지는
32비트, ±2,147,483,647이어서 2 GiB가 넘는 파일 크기 합계는 `0.0`에서 시작해야 했습니다.)

ProperTee의 다른 모든 타입 규칙처럼, 범위를 벗어나면 사용 지점에서 크게 실패합니다 — 조용한
랩어라운드도, 조용한 소수 승격도 없습니다:

- 정수 **리터럴**은 범위에 들어와야 합니다. 더 크면 런타임 에러입니다:
  `Integer literal out of range: 9007199254740992 is larger than 9,007,199,254,740,991`. 범위가
  대칭이므로 `-9007199254740991`은 그대로 쓸 수 있습니다.
- 결과가 범위를 벗어나는 정수 **산술**(`+`, `-`, `*`)은 런타임 에러입니다:
  `Integer overflow: the result is outside ±9,007,199,254,740,991`. 단항 `-`와 `%`는 오버플로할 수
  없고, `/`는 항상 소수를 만듭니다.
- 정수의 `SUM`은 `+`처럼 순서대로 더하며, 중간 합계가 범위를 벗어나면 뒤의 인자가 되돌려 놓더라도
  같은 에러입니다: `SUM(9007199254740991, 1, -1)`은 실패합니다.
- 정수를 만드는 빌트인 — `FLOOR`, `CEIL`, `ROUND`, `TRUNC`(소수에서, `digits` 없이) — 도 결과가
  범위를 벗어나면 같은 에러를 냅니다. `ABS`는 오버플로할 수 없습니다. `digits`를 주면 네 반올림
  빌트인은 소수를 만들므로 오버플로하지 않습니다([자릿수 반올림](#자릿수-반올림)).
- **데이터와 호스트.** `JSON_PARSE`와 `TO_NUMBER`는 범위 안의 정수 표기를 정수로, 범위 밖의 것을
  소수로 읽습니다 — 데이터 변환은 스크립트 산술이 아니고, JSON 왕복은 그대로 유지됩니다. 소수는
  유효숫자 약 16자리를 담으므로 그런 표기는 가장 가까운 소수가 됩니다: `9007199254740993`은
  `9007199254740992`로 읽힙니다. 호스트가 주는 수 — `MILTIME()`, 파일의 크기와 시각, 넘겨받은
  값 — 도 범위 안이면 정수입니다. 이 수들은 유한해야 합니다(스펙 v0.36.0): `Infinity`나 `NaN`이 든
  속성이나 주입된 전역 변수는 실행이 시작되기 전에 멈추고, 외부 함수의 결과에 있으면 에러 Result,
  호스트 내장 함수의 결과에 있으면 런타임 에러입니다 —
  `rates.2 is Infinity, which ProperTee numbers cannot represent`.

범위를 넘어 계산하려면 소수를 쓰세요: `MILTIME() * 1000000`(나노초)은 오버플로이고,
`MILTIME() * 1000000.0`은 유효숫자 약 16자리의 소수입니다. (JavaScript 런타임은 아직
`1000000.0` 같은 정합 소수를 정수와 구분하지 못해서 거기서는 여전히 오버플로입니다.
[v0.33.0 변경 이력](#v0330--정수는-9007199254740991까지) 참고.)

### 참/거짓 판별 (Truthiness)

`if` 조건과 `loop` 조건은 **불리언** 값을 요구합니다:

- `true` — 분기 실행 / 루프 계속
- `false` — 분기 건너뜀 / 루프 종료
- **다른 타입은 런타임 에러:** `Condition requires a boolean value`

암묵적 강제 변환은 없습니다 — `0`, `""`, `[]`, `{}`는 "falsy"가 아니라 조건에서 타입 에러이며, 논리 연산자의 엄격성과 일치합니다. (spec v0.6.0까지는 비불리언 조건이 조용히 거짓 취급되었습니다. v0.7.0에서 시끄러운 에러로 변경 — 변경 이력의 마이그레이션 노트 참고.)

## 변수

변수는 할당으로 생성됩니다. 선언 키워드가 필요 없습니다.

```
x = 10
name = "Alice"
items = [1, 2, 3]
```

정의되지 않은 변수를 참조하면 런타임 에러가 발생합니다.

### 값 의미론

모든 할당은 우변의 **깊은 복사(deep copy)**를 생성합니다. 변수를 수정해도 객체와 배열을 포함하여 다른 변수에 영향을 주지 않습니다:

```
a = {"x": 1}
b = a           // b는 독립적인 복사본
b.x = 99
PRINT(a.x)      // 1 — a는 변경되지 않음
```

이는 값이 경계를 넘는 모든 곳에 적용됩니다: 변수 할당, 프로퍼티/요소 할당, 함수 인자, 루프가 도는 컬렉션, 루프 변수, 스레드 전역 스냅샷.

할당은 우변을 먼저 계산하고 그다음 대상의 자리를 계산합니다. 그래서 `rows.$i = next()`에서 설정되는 요소는 `next()`가 실행된 뒤의 `i`가 가리키는 요소입니다 (스펙 v0.37.0부터 순서를 명시; 두 런타임 모두 이미 이렇게 동작했음).

### `::` 전역 변수 접두사

함수 내부에서 일반 변수 이름은 **지역** 변수만 접근합니다. 함수 내에서 전역 변수를 읽거나 쓰려면 `::` 접두사를 사용합니다:

```
x = 10

function readGlobal() do
    return ::x          // 전역 x를 읽음
end

function writeGlobal() do
    ::x = 42            // 전역 x에 쓰기
end

function localOnly() do
    x = "local"         // 지역 x를 생성
    return x            // "local" 반환
end

readGlobal()             // 10
writeGlobal()
PRINT(x)                 // 42
localOnly()
PRINT(x)                 // 42 (localOnly에 의해 변경되지 않음)
```

**최상위 레벨** (함수 외부)에서는 `x`와 `::x`가 동일합니다 — 둘 다 전역을 접근합니다.

**규칙:**
- 함수 내부와 multi 설정 단계: 일반 `x`는 지역 전용. 전역 접근에는 `::x` 사용.
- 생성된 스레드 내부: `::x`는 전역 스냅샷에서 읽음. `::x = value`는 런타임 에러 (스레드 순수성).
- 내장 프로퍼티 (호스트가 `-p`로 주입): 함수 내부와 multi 설정 단계에서 `::` 필요.
- multi 결과 변수와 루프 변수: `::` 없이 접근 가능 (지역 변수임).
- 함수 이름과 내장 함수: 별도로 해석되어 `::` 불필요.

## 연산자

### 산술

| 연산자 | 연산 | 피연산자 타입 | 결과 |
|---|---|---|---|
| `+` | 덧셈 | 숫자 + 숫자 | 숫자 |
| `+` | 연결 | 문자열 + 임의 | 문자열 |
| `+` | 연결 | 임의 + 문자열 | 문자열 |
| `-` | 뺄셈 | 숫자 - 숫자 | 숫자 |
| `*` | 곱셈 | 숫자 * 숫자 | 숫자 |
| `/` | 나눗셈 | 숫자 / 숫자 | 숫자 (항상 소수) |
| `%` | 나머지 | 숫자 % 숫자 | 숫자 |
| `-` (단항) | 부정 | 숫자 | 숫자 |

`+`에서 한쪽 피연산자가 문자열이면, 다른 값은 내부적으로 `TO_STRING()`을 사용하여 문자열로 변환됩니다. 문자열이 아닌, 숫자가 아닌 조합 (예: 불리언 + 불리언)은 런타임 에러입니다.

0으로 나누기는 런타임 에러입니다.

### 비교

| 연산자 | 연산 | 피연산자 타입 |
|---|---|---|
| `==` | 같음 | any == any |
| `!=` | 같지 않음 | any != any |
| `>` | 초과 | 숫자 > 숫자 |
| `<` | 미만 | 숫자 < 숫자 |
| `>=` | 이상 | 숫자 >= 숫자 |
| `<=` | 이하 | 숫자 <= 숫자 |

동등 비교(`==`, `!=`)는 모든 타입에서 동작합니다. 값은 참조가 아닌 내용으로 비교됩니다 — `{} == {}`는 `true`입니다. `null`은 빈 객체이므로 `null == {}`도 `true`입니다([`null`은 빈 객체입니다](#null은-빈-객체입니다)). 관계 연산자(`>`, `<`, `>=`, `<=`)는 양쪽 피연산자가 모두 숫자여야 합니다.

### 논리

| 연산자 | 연산 | 피연산자 타입 |
|---|---|---|
| `and` | 논리 AND | boolean and boolean |
| `or` | 논리 OR | boolean or boolean |
| `not` | 논리 NOT | not boolean |

모든 논리 연산자는 **불리언 피연산자를 요구**합니다. 숫자나 문자열을 `and`/`or`에 사용하면 런타임 에러입니다.

평가는 좌→우로 **단축 평가(short-circuit)** 됩니다: `false and X`와 `true or X`는 `X`를 아예 평가하지 않으며(부수효과 포함), 피연산자의 타입 검사도 실제로 평가될 때만 수행됩니다. 덕분에 존재 확인 가드 관용구가 가능합니다:

```
if HAS_KEY(obj, "k") and obj.k == 1 then   // "k"가 없으면 obj.k는 아예 평가되지 않음
    ...
end
```

(spec v0.6.0까지는 양쪽 모두 항상 평가되었습니다.)

### 우선순위 (낮은 것에서 높은 것 순)

1. `or`
2. `and`
3. `==` `!=` `>` `<` `>=` `<=`
4. `+` `-`
5. `*` `/` `%`
6. `-` (단항), `not`
7. `.` (멤버 접근)

괄호 `()`로 우선순위를 변경할 수 있습니다.

> **⚠️ `not`은 비교보다 강하게 결합합니다** (Lua와 동일): `not a == b`는 `not (a == b)`가 **아니라** `(not a) == b`로 파싱됩니다. `a`가 불리언이 아니면 시끄럽게 실패하고(`not`은 불리언 필요), 양쪽 다 불리언이면 두 해석이 우연히 일치하지만 — `a`만 불리언이고 `b`가 아니면 **조용히 항상 `false`** 가 됩니다. 동등 비교는 타입을 가로질러 허용되고 불리언은 비불리언과 절대 같지 않기 때문입니다:
>
> ```
> status = true
> if not status == "done" then    // (not status) == "done" → status가 무엇이든 false
>     PRINT("절대 실행되지 않음")
> end
> ```
>
> 부등 비교는 `a != b`(권장) 또는 `not (a == b)`로 쓰세요.

## 문자열

문자열은 큰따옴표로 감쌉니다. 지원되는 이스케이프 시퀀스:

| 이스케이프 | 문자 |
|---|---|
| `\"` | 큰따옴표 |
| `\\` | 백슬래시 |
| `\n` | 줄바꿈 |
| `\t` | 탭 |
| `\r` | 캐리지 리턴 |

인식되지 않는 이스케이프(예: `\d`)는 그대로 유지됩니다 (리터럴 백슬래시 + 문자).

```
msg = "She said \"hello\""
path = "C:\\Users\\file"
multiline = "line1\nline2"
```

문자열은 **불변**입니다. 문자열 연산은 새 문자열을 반환합니다.

### 문자열 인덱싱

문자열은 `.` 연산자로 1-기반 문자 접근을 지원합니다:

```
s = "hello"
s.1     // "h"
s.5     // "o"
```

위치는 1부터 `LEN(s)`까지의 정수여야 합니다: `s.0`, `s.6`, 그리고 `i = 1.5`일 때 `s.$i`는
런타임 에러입니다(`String index out of bounds`, `String index must be an integer`).

## 배열

배열은 순서가 있고, 1-기반이며, 혼합 타입을 포함할 수 있습니다.

```
nums = [10, 20, 30]
mixed = [1, "two", true, [4, 5]]
empty = []
```

### 배열 접근 (1-기반)

```
nums.1      // 10 (첫 번째 요소)
nums.3      // 30 (세 번째 요소)
```

인덱스는 읽을 때나 대입할 때나 1부터 `LEN(nums)`까지의 정수여야 합니다: `nums.0`, `nums.4`, 그리고
`i = 1.5`일 때 `nums.$i`는 런타임 에러입니다(`Array index out of bounds`,
`Array index must be an integer`). `2.0` 같은 정합 소수는 인덱스 `2`입니다.

### 배열 변경

직접 요소 할당으로 배열을 변경할 수 있습니다:

```
nums.1 = 99     // nums는 이제 [99, 20, 30]
```

내장 배열 함수 (`PUSH`, `POP`, `CONCAT`, `SLICE`)는 **새** 배열을 반환하며 원본을 변경하지 않습니다.

### 범위 배열

`[start..end]`는 `start`부터 `end`까지 (포함)의 배열을 생성합니다. 선택적 step으로 증가값을 제어합니다:

| 문법 | 결과 |
|---|---|
| `[1..5]` | `[1, 2, 3, 4, 5]` |
| `[1..6, 2]` | `[1, 3, 5]` |
| `[10..5, 1]` | `[10, 9, 8, 7, 6, 5]` |
| `[0.0..0.3, 0.1]` | `[0.0, 0.1, 0.2, 0.3]` |
| `[5..1]` | `[5, 4, 3, 2, 1]` (자동 step -1) |

- 양쪽 경계와 step은 모두 숫자여야 합니다
- Step은 양수여야 합니다 (기본값 `1`). 방향은 start와 end에서 추론
- Step이 `0` 또는 음수이면 런타임 에러
- 경계와 step은 표현식 가능: `[1..n]`, `[a..b, c]`

## 객체

객체는 순서가 있는 키-값 쌍으로, 문자열 키를 사용합니다.

```
person = {"name": "Alice", "age": 30}
config = {"special-key": true, 1: "one"}
empty = {}
```

객체 키는 따옴표 문자열 또는 정수(문자열 키로 저장)여야 합니다. 일반 식별자는 키로 사용할 수 없습니다.

### 객체 접근

| 패턴 | 문법 | 사용 사례 |
|---|---|---|
| 정적 | `obj.name` | 알려진 프로퍼티 이름 |
| 따옴표 키 | `obj."special-key"` | 특수 문자가 포함된 키 |
| 변수 키 | `obj.$varName` 또는 `obj.$::varName` | 변수에 저장된 키 이름 (전역은 `$::`) |
| 계산 키 | `obj.$(expression)` | 표현식으로 결정되는 키 |
| 숫자 키 | `obj.1` | 배열과 문자열은 1-기반 인덱스. 객체는 정수가 문자열 키 `"1"`이 됨 (읽기와 쓰기 모두). |

```
key = "name"
person.$key          // "Alice" (person.name과 동일)
person.$("na" + "me") // "Alice"
```

`$::var`는 전역 변수를 키로 접근합니다 (`$(::var)`와 동일).

존재하지 않는 프로퍼티에 접근하면 런타임 에러가 발생합니다. `HAS_KEY`는 먼저 물어보고, `GET`은 없을 수도 있는 것을 읽습니다 — [없을 수도 있는 데이터](#없을-수도-있는-데이터) 참고.

### 객체 변경

프로퍼티는 할당으로 추가하거나 수정할 수 있습니다:

```
person.email = "alice@example.com"    // 새 프로퍼티 추가
person.age = 31                       // 기존 프로퍼티 수정
```

정수 키는 읽기와 쓰기 모두에서 문자열 키가 됩니다:

```
obj = {}
obj.1 = "first"      // obj는 {"1": "first"}
obj.2 = "second"     // obj는 {"1": "first", "2": "second"}
PRINT(obj.1)          // "first" (키 "1"을 읽음)
PRINT(obj."1")        // "first" (동일)
```

### 중첩 접근

접근 패턴은 중첩 구조에서 체인됩니다:

```
data = {"users": [{"name": "Alice"}, {"name": "Bob"}]}
data.users.1.name    // "Alice"
data.users.2.name    // "Bob"
```

## 제어 흐름

### If / Elseif / Else

```
if condition then
    // 문장들
end

if condition then
    // 문장들
else
    // 문장들
end

if condition then
    // 문장들
elseif condition then
    // 문장들
elseif condition then
    // 문장들
else
    // 문장들
end
```

조건은 위에서 아래로 검사되며, 처음으로 `true`가 된 가지가 실행되고 그 뒤는 — 이후의 조건 포함 — 전부 건너뜁니다(`elseif` 조건은 도달했을 때만 평가되고, 타입 검사도 그때만 수행). 어떤 조건도 맞지 않으면 선택적 `else` 가지가 실행됩니다. 평가되는 조건은 모두 불리언이어야 합니다(참/거짓 판별 참고). `end` 하나가 체인 전체를 닫습니다 — `elseif`는 spec v0.9.0에서 추가되었으며, 이전에는 다분기마다 `else if ... end`를 중첩해 `end`를 쌓아야 했습니다(그 형태도 여전히 동작합니다).

### 루프

**조건 루프** — 조건이 `true`인 동안 반복(비불리언 조건은 `if`와 동일하게 런타임 에러):

```
i = 0
loop i < 10 do
    i = i + 1
end
```

**값 루프** — 컬렉션을 반복:

```
loop item in [10, 20, 30] do
    PRINT(item)
end
```

**키-값 루프** — 키/인덱스와 함께 반복:

```
// 배열: 키는 1-기반 인덱스
loop i, val in ["a", "b", "c"] do
    PRINT(i, val)    // 1 a, 2 b, 3 c
end

// 객체: 키는 프로퍼티 이름
loop k, v in {"x": 1, "y": 2} do
    PRINT(k, v)      // x 1, y 2
end
```

**루프는 컬렉션의 복사본을 돕니다.** 복사본은 루프가 시작할 때 만듭니다 (스펙 v0.48.0). 본문이 컬렉션을
바꾸면 변수는 바로 바뀌고, 루프가 끝난 뒤에도 바뀐 값이 남습니다. 루프는 시작할 때의 요소를 그때의 값
그대로 줍니다:

```
a = [{"x": 1}, {"x": 2}]
loop v in a do
    a.2.x = 9
    PRINT(v.x, a.2.x)            // 1 9, 2 9
end
PRINT(a)                         // [ { "x": 1 }, { "x": 9 } ]

list = [1, 2, 3]
loop v in list do
    list = PUSH(list, v * 10)    // 세 번 실행: 추가한 요소는 돌지 않음
end
PRINT(list)                      // [ 1, 2, 3, 10, 20, 30 ]
```

그래서 키-값 루프로 요소를 하나씩 바꿀 수 있습니다. 본문에서 `prices.$i`는 지금의 요소이고, `price`는
시작할 때 값의 복사본입니다:

```
prices = [100, 250]
loop i, price in prices do
    prices.$i = price * 2
end
PRINT(prices)                    // [ 200, 500 ]
```

본문이 추가한 요소까지 돌려면 조건 루프에서 위치를 직접 셉니다:

```
list = [3]
i = 1
loop i <= LEN(list) do
    if list.$i > 1 then list = PUSH(list, list.$i - 1) end
    i = i + 1
end
PRINT(list)                      // [ 3, 2, 1 ]
```

### 무한 루프

기본적으로 루프는 1000회 반복으로 제한됩니다 (호스트에서 설정 가능). 무제한 반복을 허용하려면 `infinite` 키워드를 추가합니다:

```
loop condition infinite do
    // 조건이 거짓이 되거나 break할 때까지 실행
end

loop item in collection infinite do
    // 크기에 관계없이 전체 컬렉션을 순회
end
```

`infinite` 없이 반복 제한을 초과하면 런타임 에러가 발생합니다.

### Break와 Continue

```
loop i < 100 do
    if i == 5 then break end        // 루프 종료
    if i % 2 == 0 then continue end // 다음 반복으로 건너뜀
    PRINT(i)
end
```

`break`와 `continue`는 가장 안쪽의 루프에만 영향을 줍니다. *둘러싼* 루프는 어휘적입니다: 같은 함수 본문에서 문장을 둘러싼 루프이며, 호출자의 루프는 절대 아닙니다. monitor 본문은 각 iteration이 함수 호출처럼 실행되므로 함수 본문으로 칩니다. `multi` 설정 단계는 경계가 아닙니다 — 거기서 `break`나 `continue`는 설정 단계 안이든 블록 바깥이든 자기 루프에 작용합니다. 그런 루프가 없는 `break`나 `continue`는 첫 문장 전에 로드 시점에서 거부됩니다 (스펙 v0.37.0): `'break' must be inside a loop`, `'continue' must be inside a loop`. 그 전에는 함수의 `break`가 호출자의 루프를 끝냈고, 어떤 루프에도 없는 것은 런타임에 따라 무시되거나 실행을 끝냈습니다.

### 디버그 문

`debug` — 디버거를 위한 명시적 중단점. 플레이그라운드의 디버그 모드에서 각 `debug` 문에서 실행이 일시 중지됩니다. 일반 실행에서 `debug`는 아무 동작도 하지 않습니다(no-op). 문이 유효한 모든 위치에 배치할 수 있습니다.

디버그 모드에서 명시적 `debug` 문과 라인 브레이크포인트는 main 논리 스레드뿐 아니라 `multi`
워커로 실행되는 함수에도 적용됩니다. 각 중단은 논리 스레드를 식별하고 해당 워커의 지역 변수,
전역 스냅샷, 콜스택을 노출합니다. step은 이를 설정한 워커에 계속 묶이지만, 명시적 브레이크포인트는
다른 워커를 중단시킬 수도 있습니다. monitor iteration은 의도적으로 제외합니다. 따라서 디버그
모드에서도 monitor 본문의 `debug`는 no-op입니다.

## 함수

```
function add(a, b) do
    return a + b
end

result = add(3, 4)    // 7
```

### 반환 값

- `return value` — 지정된 값을 반환
- `return` (단독) — `{}`를 반환
- return 문 없음 — `{}`를 반환

`return`의 값은 `return` 줄에서 시작합니다 (스펙 v0.37.0). 줄바꿈은 문장을 끝내지 않으므로([세미콜론](#세미콜론)) 단독 `return`은 다음 줄을 값으로 가져갑니다 — `return` 다음 줄에 `PRINT("x")`가 있으면 `x`를 출력하고 `{}`를 반환했습니다. 값이 다음 줄에서 시작하는 `return`은 로드 시점에 거부됩니다: `The value of 'return' must start on the same line`. 단독 `return`은 여전히 블록을 끝낼 수 있습니다: `return` 다음에 `end`, `else`, `elseif`.

함수는 그 정의가 실행된 뒤에 존재합니다: 정의는 실행이 닿을 때 실행되는 문장이고, 같은 이름의 뒤쪽 정의가 앞쪽 정의를 대체합니다 (스펙 v0.37.0부터 명시). 유일한 예외는 [`onerror` 핸들러](#onerror)이며, 핸들러 전에 런타임은 실행이 닿지 않은 root 정의들을 실행합니다.

함수 본문은 `onstop` 블록으로 끝날 수 있습니다 (스펙 v0.39.0). 이 블록은 그 함수가 `multi` 워커의 함수이고 `STOP_THREAD`가 그 워커를 끝낼 때만 실행됩니다 — [스레드 멈추기](#스레드-멈추기)를 보세요.

### 인자

- 누락된 인자는 `{}` (빈 객체)로 기본 설정
- 선언된 매개변수를 초과하는 인자는 런타임 에러
- 모든 인자는 **값에 의한 호출(call-by-value)** — 함수는 복사본을 받습니다. 함수 내부에서 매개변수를 수정해도 호출자의 변수에 영향을 주지 않습니다.

```
function greet(name, title) do
    if title == {} then
        return "Hello, " + name
    end
    return "Hello, " + title + " " + name
end

greet("Alice", "Dr.")    // "Hello, Dr. Alice"
greet("Bob")             // "Hello, Bob" (title은 {}로 기본 설정)
```

### 재귀

함수는 자기 자신을 재귀적으로 호출할 수 있습니다:

```
function factorial(n) do
    if n <= 1 then return 1 end
    return n * factorial(n - 1)
end
```

### 이름 해석

함수 호출 `NAME(...)`은 다음 순서로 해석됩니다 (스펙 v0.11.0부터 명세됨):

1. 호스트가 `NAME`을 차단했다면(ignored functions) 그 호출은 무효 — 존재 자체가 스크립트 전체를 로드 시점에 거부시킵니다(스펙 v0.14.0): `'NAME' is not available in this environment`. [호스트 환경 제한](#호스트-환경-제한) 참고.
2. 스크립트가 정의한 `NAME` 함수.
3. 빌트인 함수와 호스트가 등록한 외부 함수.

따라서 스크립트가 정의한 함수는 같은 이름의 빌트인·외부 함수를 **가립니다** — 그리고 새 빌트인을 추가하는 스펙 릴리스가 기존 스크립트의 호출 해석을 바꾸는 일이 없어집니다. 3단계 안에서 카탈로그 빌트인 이름으로 등록한 외부 함수는 해당 빌트인을 대체합니다. **인터프리터 디스패치 이름** — `PRINT`, `PRINTF`, `SLEEP`, `FAIL`, `UNWRAP`, `STOP_THREAD`, `KILL_THREAD`, `PROGRESS` — 은 아예 대체할 수 없습니다: 이 이름으로 외부 함수를 등록하는 것 자체가 등록 시점의 **호스트 API 에러**입니다(스펙 v0.13.0, `PRINTF`는 v0.30.0부터, `STOP_THREAD`/`KILL_THREAD`는 v0.39.0부터, `PROGRESS`는 v0.45.0부터; 이전에는 `PRINT`/`SLEEP`은 구현 정의, `FAIL`/`UNWRAP` 등록은 조용히 무시).

스펙 v0.12.0부터 스크립트는 애초에 전부-대문자 함수 이름을 정의할 수 없으므로([예약된 함수 이름](#예약된-함수-이름) 참고), 스크립트 함수와 빌트인의 충돌 자체가 성립하지 않습니다; 위 순서는 예약되지 않은 이름으로 등록된 호스트 외부 함수라는 잔여 케이스에 여전히 적용됩니다.

### 예약된 함수 이름

전부-대문자 네임스페이스는 런타임과 호스트의 것입니다 (스펙 v0.12.0). 스크립트는 이름이 전부 대문자인 — 대문자로 시작하고 대문자·숫자·언더스코어만으로 이루어진(`^[A-Z][A-Z0-9_]*$`) — 함수를 정의할 수 없습니다. 정의 자체가 정의 위치에서의 런타임 에러입니다:

```
function LEN(x) do    // Runtime error: Cannot define function 'LEN':
    return 0          //   all-uppercase names are reserved for built-in
end                   //   and host functions
```

이 규칙은 현재 빌트인으로 존재하는 이름만이 아니라 **모든** 전부-대문자 이름에 적용됩니다 — 그래서 미래의 스펙 릴리스가 스크립트 코드와 충돌할 걱정 없이 새 빌트인을 추가할 수 있습니다. 이로써 얻는 것: ALL-CAPS 호출은 언제나 빌트인 또는 호스트 제공 함수라는 것이 관례가 아니라 **보장된 사실**이 됩니다. 소문자가 섞인 이름(`Foo`, `getBalance`, `get_balance`)은 제한이 없습니다. 변수 이름은 영향받지 않습니다(`MAX = 10`은 합법 — 변수와 함수는 별도 네임스페이스).

## Import와 모듈

Import를 사용하면 외부 전역을 노출하지 않고 다른 ProperTee 소스의 재사용 함수를 호출할 수
있습니다.

```
import util.file as file
import util.file.1 as file_v1

file::init("/data")
text = file::read("input.txt")
```

실행되는 스크립트가 **Entry**이고, 그것이 import하는 소스가 **module**입니다. Module도 다른 module을
import할 수 있습니다 (스펙 v0.47.0, [Module의 import](#module의-import)).

### 문법과 로드 규칙

- 문법은 `import ID ('.' ID)* ('.' N)? as alias`입니다. 각 segment는 따옴표 없는
  식별자이며 동적·quoted segment는 허용하지 않습니다.
- 마지막 숫자 segment는 정확한 버전입니다. `N`은 정규형 양의 32비트 정수입니다.
  `.1`은 유효하지만 `.0`, `.01`은 유효하지 않습니다.
- import는 소스 맨 앞, 모든 statement보다 앞에만 올 수 있습니다. `import`와 `as`는
  예약어입니다.
- `library` 선언은 없습니다. 모든 소스는 직접 실행할 수도, import할 수도 있습니다.
- Entry의 첫 statement를 실행하기 전에 module의 import까지 포함한 모든 import를
  resolve·parse·validate합니다. resolver나 module 부재, 잘못된 module, 한 소스 안의 alias 중복이나
  동일 resolved module/version 중복, 순환 import는 출력·부수효과 전에 전체 run을 거부합니다.

호스트 resolver는 `(moduleId, requestedVersion)`을 변경 불가능한 소스, 안정적인 source id,
resolved version으로 바꿉니다. 버전 생략은 호스트의 active/latest 선택이고, `.N`은 정확한
버전을 요구합니다. Reference CLI는 `util.file`을 `util/file.N.tee`에 매핑하여 가장 큰
숫자 `N`을 고르고 version 파일이 하나도 없을 때만 `util/file.tee`로 fallback합니다. 찾는 곳은
Entry가 있는 폴더의 아래이며, `--module-root`를 주면 그 폴더의 아래입니다.
TeeBox는 module id를 그대로 `scriptId`로 사용하고, 생략 시 active version을 사용하며,
script version은 숫자만 허용합니다.

### 실행과 가시성

직접 실행은 변하지 않아 모든 top-level statement가 실행됩니다. Import mode에서는 top-level
statement를 실행하지 않고 source root 바로 아래의 함수 정의만 등록합니다. 모듈의 `onerror`
핸들러는 import mode에서 건너뛰며 (스펙 v0.37.0), 로드 시점 검사는 entry 스크립트처럼 모듈에도
적용됩니다. 따라서 같은 소스에
top-level 자체 테스트 코드를 두어도 import 시에는 실행되지 않습니다. 초기화가 필요하면
`file::init(...)` 같은 일반 함수를 명시적으로 호출합니다.

경계를 넘어 보이는 것은 `alias::function(...)`뿐입니다. Module의 전역은 Entry도 다른 module도
읽거나 쓸 수 없고, module은 Entry의 함수를 호출할 수 없습니다. Alias는 import를 쓴 소스의 것이므로
각 소스는 자기 alias로만 호출합니다. 각 resolved module/version은 처음에 비어 있는 독립 전역을
가지며, 모듈 내부의 qualifier 없는 helper 호출은 같은 모듈에서 해석합니다. 함수 인자와 반환값은
모듈 경계에서 deep copy합니다.

`multi` 진입 시 Entry 전역과 로드된 모든 module 전역을 함께 snapshot합니다. Worker가 import
함수를 호출하면 해당 module snapshot을 읽으며 module 전역을 쓸 수 없습니다. Entry 함수의
`::` 쓰기와 같은 purity error를 사용합니다. Monitor iteration도 같은 snapshot을 사용하고
계속 디버깅에서 제외됩니다. 디버그 가능 호스트는 stop·error·call site를 source id와 line,
column으로 식별하므로 worker에서 실행되는 함수를 포함한 import 함수의 라인을 Entry와 혼동하지
않고 조사할 수 있습니다.

### Module의 import

Module도 Entry처럼 자기 소스 맨 앞에서 import합니다 (스펙 v0.47.0):

```
// report.tee
import util.file as file
import util.config as config

function save(text) do
    file::write(config::output_dir() + "/report.txt", text)
end
```

```
// Entry
import report as report
import util.config as config

config::init("/data")
report::save("done")     // report에서도 "/data"가 보입니다
```

- **Alias는 그 소스의 것입니다.** 위의 `file`은 `report.tee` 안에만 있습니다. Entry가
  `file::write(...)`를 부르려면 `util.file`을 직접 import해야 하며, 이름은 다르게 붙여도 됩니다.
  자기가 import하지 않은 alias로 부르면 `Unknown module alias 'file'` 에러입니다.
- **Module id는 한 run의 모든 소스에서 같은 module을 뜻합니다.** import하는 module이 있는 폴더를 기준으로
  찾지 않습니다. 두 파일이 나란히 있어도 module `util.report`는 `import util.config as config`라고 씁니다.
  `util/report.tee`를 직접 실행하려면 reference CLI에 `util`이 들어 있는 폴더를 `--module-root`로 줍니다.
- **각 module/version은 한 run에 하나뿐**이며, 누가 import하든 같습니다. Entry의 `config`와
  `report.tee`의 `config`는 전역까지 같은 module입니다. 한 곳에서 `config::init(...)`으로 정한 값을 다른
  모든 곳에서 봅니다. Module을 저절로 초기화하는 것은 없으므로 `init`은 보통 Entry에서 부릅니다.
- **버전이 다르면 다른 module**이며 전역도 따로 가집니다. `util.config.1`과 `util.config.2`를 한 run에서
  서로 다른 소스가 쓸 수도, 한 소스가 두 alias로 쓸 수도 있습니다.
- **버전을 생략한 import는 한 run 안에서 늘 같은 버전입니다.** 호스트에 `util.config`를 한 번만 묻고,
  그렇게 쓴 모든 소스가 그 답을 받습니다.
- **Module은 서로 순환해서 import할 수 없습니다.** 직접이든 다른 module을 거치든 첫 statement 전에 run을
  거부하고, 에러에 순환 경로를 보여 줍니다: `Circular import: report -> util.config -> report`. 양쪽에
  모두 필요한 것은 둘이 함께 import하는 다른 module로 옮깁니다.
- **Module의 import에서 난 에러는 그 module의 위치로 표시합니다**: `Runtime Error at <source id> line
  1:1: Module 'util.file' was not found`.

## 변수 스코프

### 전역과 지역

최상위 레벨에서 할당된 변수는 **전역**입니다. 함수 내에서 할당된 변수는 해당 함수 호출에 **지역적**입니다. 함수 내에서 전역 변수는 `::` 접두사로만 접근할 수 있습니다.

```
x = "global"

function example() do
    x = "local"       // 지역 x를 생성
    PRINT(x)           // "local"
    PRINT(::x)         // "global" (::로 전역 읽기)
end

example()
PRINT(x)               // "global" (변경되지 않음)
```

### 조회 순서

**최상위 레벨:**

1. 전역 변수
2. 내장 프로퍼티

**함수 내부와 multi 설정 단계 (일반 `x`):**

1. 지역 스코프 (가장 안쪽부터 — 중첩 함수 호출)
2. Multi 블록 결과 변수
3. 찾을 수 없으면 에러 (`::` 사용 힌트 포함)

**함수 내부와 multi 설정 단계 (`::x`):**

1. 전역 변수 (또는 multi 컨텍스트의 스레드 스냅샷)
2. 내장 프로퍼티

### 루프에서의 스코프

루프 변수 (`item`, `key`, `val`)는 동일한 스코프 규칙을 따릅니다 — 함수 내부이면 지역, 아니면 전역. `::` 없이 항상 접근 가능합니다.

## Multi 블록 (협력적 동시성)

`thread` 키워드를 사용하여 `multi` 블록 내에서 임의의 함수를 동시에 실행할 수 있습니다. 결과는 하나의 객체에 수집됩니다.

**병렬(parallelism)이 아니라 동시성(concurrency)입니다.** ProperTee 스레드는 협력적으로 스케줄됩니다: 어느 순간에도 스레드 하나만 실행되며, 문장 경계에서 결정론적 라운드로빈 순서로 인터리빙됩니다. 따라서 `multi` 블록은 CPU 바운드 작업을 빠르게 만들지 않습니다. 이득은 *대기의 중첩*에서 나옵니다 — 한 스레드가 `SLEEP`, `SHELL`, `HTTP*`, async 외부 함수, 호스트 I/O에서 블록되어 있는 동안 다른 스레드들이 계속 실행됩니다. 그 대가로 얻는 것은 재현성입니다: 같은 스크립트는 매 실행마다 같은 인터리빙과 같은 출력 순서를 내며, 데이터 레이스도 락도 없습니다.

```
function worker(name) do
    PRINT(name + " started")
    return name + " done"
end

multi result do
    thread resultA: worker("A")
    thread resultB: worker("B")
end

PRINT(result.resultA.value)   // "A done"
PRINT(result.resultB.value)   // "B done"
```

### 문법

```
multi resultVar limit K do     // resultVar와 limit 절은 선택 사항
    thread key: funcCall()     // 이름 있는 결과 항목
    thread : funcCall()        // 이름 없음 (위치 기반 자동 키)
monitor intervalMs             // 선택적 monitor 절
    // monitor 본문
end
```

- `resultVar` — 모든 스레드 완료 후 결과 컬렉션을 받는 변수. 선택 사항; fire-and-forget에는 생략 (`multi do ... end`).
- `limit K` — 선택적 동시성 상한 (스펙 v0.19.0): 최대 `K`개의 스레드만 동시에 실행되고 나머지는 spawn 순서로 대기. [동시성 상한](#동시성-상한-limit) 참고.
- `do` — 선택적 결과 변수와 limit 절 뒤에 필수 키워드.

### thread

`thread`는 multi 블록 내에서 함수 호출을 동시 실행 예약하는 데 사용됩니다:

- `thread key: funcCall()` — 식별자 키 (문자열 `"key"`)
- `thread "key": funcCall()` — 문자열 리터럴 키 (특수 문자 허용)
- `thread 42: funcCall()` — 정수 리터럴 키 (문자열 `"42"`)
- `thread $var: funcCall()` — 변수 키 (`TO_STRING()`으로 자동 문자열 변환)
- `thread $::var: funcCall()` — 전역 변수 키 (`$var`와 동일하나 전역에 직접 접근)
- `thread $(expr): funcCall()` — 표현식 키 (`TO_STRING()`으로 자동 문자열 변환)
- `thread : funcCall()` — 이름 없음, `"#1"`, `"#2"` 등으로 자동 키 부여
- `thread "": funcCall()` — 이름 없음으로 처리 (빈 문자열 키 = 이름 없음)

스레드 생성 키는 프로퍼티 접근과 동일한 `access` 문법을 사용합니다 (`obj.key`, `obj."key"`, `obj.1`, `obj.$var`, `obj.$::var`, `obj.$(expr)`). 모든 키는 내부적으로 문자열입니다.
- `thread`는 multi 블록 내에서만 사용 가능 — 다른 곳에서 사용하면 런타임 에러
- 같은 multi 블록 내 키 이름 중복은 런타임 에러 (동적 키 포함)

multi 블록의 본문은 스레드 실행 전에 **설정 단계**로 실행됩니다. 일반 코드 (if/else, 루프, PRINT)는 설정 중 즉시 실행되고, `thread` 문은 동시에 실행할 함수 호출을 수집합니다.

**설정 단계 스코프 격리:** 설정 단계는 함수 내부와 동일한 격리된 지역 스코프에서 실행됩니다. 설정 중 생성된 변수는 바깥 스코프로 유출되지 않습니다. 전역 변수 접근에는 `::` 접두사가 필요합니다.

```
multi result do
    if ::needsWorkerA == true then   // 전역 읽기에 :: 필요
        thread rA: workerA()
    end
    thread rB: workerB()
    PRINT("설정 완료")
    i = 1                            // 설정 단계의 지역 변수, 유출되지 않음
end
// i는 여기서 정의되지 않음
```

수집된 모든 `thread` 호출은 설정 단계가 끝날 때 (`end` 또는 `monitor`에서) 동시에 시작됩니다 — 단, `limit` 절이 있으면 동시 실행 개수가 상한으로 제한됩니다 ([동시성 상한](#동시성-상한-limit) 참고).

### 결과 수집

`resultVar`는 모든 스레드 결과를 포함하는 **맵/객체**를 받습니다:

- **이름 있는 스레드** (`key: func()`): 컬렉션에서의 키는 사용자가 제공한 이름
- **이름 없는 스레드**: 키는 `"#"` 뒤에 이름 없는 스레드 중 1-기반 위치 (`"#1"`, `"#2"` 등) — 이름 있는 스레드는 위치 슬롯을 차지하지 않음
- 각 항목은 3개 필드를 가진 **Result 객체**:

| status | ok | value |
|---|---|---|
| `"running"` | `false` | `{}` |
| `"done"` | `true` | 반환 값 |
| `"error"` | `false` | 에러 메시지 문자열 |
| `"stopped"` | `false` | `onstop` 블록이 돌려준 값, 없으면 멈춤의 메시지 — 다른 스레드가 끝냄 (스펙 v0.39.0, [스레드 멈추기](#스레드-멈추기)) |

컬렉션은 생성 시점에 `"running"` 항목으로 미리 구축됩니다. 스레드가 완료되면 항목이 제자리에서 업데이트됩니다. multi 블록이 끝난 후 모든 항목은 `"done"`, `"error"` 또는 `"stopped"`가 됩니다.

**결과 변수 스코핑:** `resultVar`는 multi 블록이 완료될 때 현재 스코프에 할당됩니다 — 최상위 레벨에서는 전역 변수가 되고, 함수 내부에서는 해당 함수 스코프의 지역 변수가 됩니다. 일반 변수 할당과 동일한 규칙을 따릅니다.

```
multi result do
    thread a: funcA()         // result.a
    thread : funcB()          // result."#1" (자동 키: 이름 없는 1번째 스레드)
    thread c: funcC()         // result.c
end

result.a.status               // "done"
result.a.value                // 이름으로 접근
LEN(result)                   // 3
loop key, val in result do    // 모든 결과 반복
    PRINT(key, val.status, val.value)
end
```

### 동적 생성

설정 단계에서 루프를 지원하여 동적 스레드 생성이 가능합니다. 설정이 격리된 스코프에서 실행되므로 루프 변수는 지역 상태로 유지됩니다:

```
multi result do
    i = 1
    loop i <= 5 infinite do
        thread : worker(i)
        i = i + 1
    end
end

// 위치로 접근 (모두 이름 없음, "#1"부터 "#5"까지 자동 키)
loop r in result do
    PRINT(r.value)
end
```

### 동적 스레드 키

스레드 키는 `$var`, `$::var`, 또는 `$(expr)` 문법을 사용하여 런타임에 계산할 수 있습니다 (프로퍼티 접근 패턴과 동일):

```
names = ["alpha", "beta", "gamma"]
multi result do
    loop name in ::names do
        thread $name: worker(name)           // 변수에서 키
    end
    thread $("delta"): worker("x")           // 표현식에서 키
end
PRINT(result.alpha.value)
PRINT(result.delta.value)
```

동적 키의 **유효성 규칙**:
- 값은 `TO_STRING()`을 통해 **자동으로 문자열로 변환** — 숫자, 불리언, 객체, 배열 모두 문자열 표현이 됨
- **빈 문자열**은 이름 없는 스레드로 처리 (`"#1"`, `"#2"` 등으로 자동 키 부여)
- multi 블록 내에서 **고유해야** 함 — 중복 키 (정적 키와 동적 키 간의 중복 포함)는 런타임 에러

### 동시성 상한 (`limit`)

결과 변수와 `do` 사이의 선택적 `limit K` 절은 동시에 실행되는 스레드 수를 상한으로 제한합니다
(스펙 v0.19.0). 상한을 넘는 스레드는 대기하고, 스레드가 하나 끝날 때마다 **spawn 순서로 다음
대기 스레드가 투입**됩니다 — 이 모델의 다른 모든 것처럼 결정론적으로.

ProperTee 스레드는 *대기*에서만 중첩되므로(위 참고), 이 상한은 실질적으로 동시 블로킹 연산의
상한입니다: `SHELL` 잡 목록에 `limit 3`을 걸면 프로세스가 한 번에 최대 3개만 존재합니다. 덕분에
잡당 스레드 하나라는 자연스러운 형태가 임의 길이의 잡 목록에 대해 안전해지고, 부하 균형은
런타임이 맡습니다(슬롯이 비면 즉시 다음 잡 투입) — 스레드 순수성 아래에서 스크립트 스스로는
할 수 없는 일입니다:

```
multi result limit 3 do
    loop job in ::jobs do
        thread $(job.name): runJob(job)    // 잡 N개, 동시 실행 최대 3개
    end
end
```

규칙:

- limit 표현식은 **`multi` 진입 시 한 번만** 평가됩니다 — 텍스트 순서대로: 전역 스냅샷 생성과
  설정 단계 실행보다 먼저.
- **양의 정수**로 평가되어야 합니다. 0, 음수, 소수, 비숫자는 런타임 에러입니다
  (`multi limit must be a positive integer`) — "0 = 무제한"은 없습니다. 명목적 숫자 정체성
  (스펙 v0.14.0)이 적용되므로 값이 정합이어도 `limit 2.0`은 에러입니다.
- `K >=` spawn된 스레드 수이면 limit이 없는 것과 정확히 같습니다. `limit 1`은 spawn 순서의
  순차 실행입니다.
- 설정 단계는 변하지 않습니다: 모든 `thread` 문은 여전히 spawn 문 시점에 인자를 평가(깊은
  복사)하고 `"running"` 결과 항목을 선등록합니다. 스레드 본문의 *시작*만 지연됩니다. 대기 중인
  스레드는 실행 중인 스레드와 외부에서 구별되지 않습니다 — Result 항목은 `"running"`이며,
  새로운 status는 없습니다.
- [monitor 감시 쓰레드](#monitor-절)는 슬롯을 소비하지 **않습니다**: 상한과 무관하게 생성되고
  동작합니다.
- 에러로 끝난 스레드도 다른 완료와 똑같이 슬롯을 해제합니다; `[THREAD ERROR]` 보고와 투입 모두
  계속됩니다.
- 차례를 기다리다 멈춘 스레드(스펙 v0.39.0)는 슬롯을 차지한 적이 없으므로, 그 자리에 다른 스레드가
  투입되지 않습니다; 실행 중에 멈춘 스레드는 끝날 때 슬롯을 해제합니다.
- `limit`은 예약어가 됩니다(v0.9.0의 `elseif`와 같은 부류): 식별자로 쓰던 스크립트는 이름을
  바꿔야 합니다.

### 스레드 순수성

multi 블록 내에서 실행되는 함수는 순수성 모델을 적용합니다:

- **읽기 가능**: `::` 경유 전역 변수 (multi 블록 시작 시 생성된 스냅샷에서 읽음)
- **쓰기 불가**: 전역 변수 — `::x = value`는 런타임 에러
- **호출 가능**: 다른 모든 함수 (사용자 정의 또는 내장)
- **생성 및 수정 가능**: 지역 변수 자유롭게 (`::`없는 일반 `x`)
- **끝낼 수 있음**: `STOP_THREAD`와 `KILL_THREAD`로 같은 블록의 다른 스레드 (스펙 v0.39.0) — 그 변수는
  여전히 볼 수도 바꿀 수도 없습니다 ([스레드 멈추기](#스레드-멈추기))
- **알릴 수 있음**: `PROGRESS`로 어디까지 했는지 (스펙 v0.45.0) — 그 블록의 monitor가 읽는 값이며,
  다른 워커는 읽을 수 없습니다 ([스레드 진행 상황](#스레드-진행-상황))

이를 통해 데이터 경합 없음이 보장됩니다 — 스레드는 서로의 변경을 볼 수 없습니다.

### 의미론

1. multi 블록 본문은 격리된 스코프에서 설정 단계로 실행 (함수처럼)되어 `thread` 호출을 수집
2. `multi` 진입 시, **설정 단계가 실행되기 전에** 전역 변수의 스냅샷이 생성 — 모든 스레드(와 monitor 감시 쓰레드)가 이 스냅샷을 참조. 설정 단계의 `::` 쓰기는 실제 전역을 갱신하지만(블록 이후에 보임) 스레드에게는 보이지 **않음**
3. 설정 완료 후 생성된 모든 함수가 동시에 시작 — `limit K` 절이 있으면 한 번에 최대 `K`개, 끝나는 스레드가 spawn 순서로 다음을 투입 (스펙 v0.19.0)
4. 결과 컬렉션은 생성 시점에 `"running"` 항목으로 미리 구축
5. 스레드는 문장 경계에서 인터리빙되며 협력적으로 실행
6. 각 스레드가 완료되면 결과 항목이 `"done"` 또는 `"error"`로 — 다른 스레드가 끝냈다면 `"stopped"`로 (스펙 v0.39.0) — 제자리 업데이트
7. monitor 감시(watchdog) 쓰레드는 각 iteration 시작 시점에 캡쳐한 스냅샷으로 결과 컬렉션을 관찰 (스펙 v0.16.0)
8. 모든 스레드가 완료되어야 `end` 이후로 실행이 계속됨
9. 결과 컬렉션은 **모든** 스레드 완료 후 `resultVar`에 할당

monitor 간격은 `multi` 진입 시 `limit` 절과 함께, 스냅샷과 설정 단계 전에 검사합니다 (스펙 v0.37.0). 그래서 간격이 범위를 벗어난 블록은 워커를 하나도 시작하지 않습니다. 설정 단계의 `return`, 또는 블록 바깥 루프에 대한 `break`나 `continue`는 설정 단계를 벗어나며, 그때까지 모은 스레드는 시작하지 않습니다. 설정 단계 안 루프에 대한 `break`나 `continue`는 그 루프에만 작용하고 설정 단계는 계속됩니다.

### Monitor 절

선택적 `monitor` 절은 multi 블록에 **감시(watchdog) 쓰레드**를 붙입니다 — 런타임이 워커들과 나란히 자동으로 생성·관리하는 쓰레드입니다(스펙 v0.16.0):

```
multi result do
    thread resultA: worker("A")
    thread resultB: worker("B")
monitor 100
    PRINT("[하트비트]")
end
```

- `monitor` 뒤의 숫자는 감시 쓰레드의 **sleep 간격**(밀리초)입니다: 감시 쓰레드는 간격만큼 sleep한 뒤 본문을 한 번 실행하기를 반복합니다. 본문 자신의 실행 시간(및 본문 안의 중단)은 주기에 더해집니다 — 고정 주기 타이머가 아니라 iteration *사이의* sleep입니다.
- 모든 워커가 끝나면 감시 쓰레드는 본문을 **마지막으로 한 번** 실행하고 종료합니다; multi 블록은 그 최종 iteration 이후에 완료됩니다. 최종 실행은 보장됩니다 — 앞선 iteration이 실패했더라도, 감시 쓰레드는 완료된 컬렉션을 최소 한 번은 관찰합니다. (최종 실행이 *언제* 시작되는지 — 마지막 워커 완료 즉시인지, 감시 쓰레드의 다음 기상 시점인지 — 는 구현 타이밍이며, 스펙은 실행된다는 사실만 약속합니다.)
- 감시 쓰레드는 **워커 쓰레드와 동일한 순수성 규칙**을 따릅니다: 전역은 읽기 전용 스냅샷(`::` 읽기 가능; `::` 쓰기는 워커와 동일한 런타임 에러)이고, 접두사 없는 이름은 지역 변수입니다. 설정 단계의 지역 변수는 볼 수 없습니다.
- 각 iteration은 함수 호출처럼 **새 지역 스코프**에서 실행됩니다 — 지역 변수는 iteration 간에 이월되지 않습니다. 지역 할당, 루프, 함수 호출 모두 본문에서 허용됩니다.
- iteration의 스코프는 바인딩 하나로 시작합니다: 결과 컬렉션 변수 — iteration 시작 시점에 찍은 컬렉션의 **캡쳐 스냅샷**(깊은 복사)을 담습니다.
- iteration이 실패하면 에러가 보고되고(`[MONITOR ERROR] ...`), 남은 중간 iteration은 건너뛰며, 최종 iteration은 여전히 실행됩니다.
- 본문의 `return`은 함수에서처럼 그 iteration을 끝내고, 감시 쓰레드는 계속 동작합니다 (스펙 v0.37.0). `break`와 `continue`는 본문 안에 루프가 있어야 하며, 없으면 로드 시점에 거부됩니다.
- 감시 쓰레드는 블록의 `limit` 절에서 면제됩니다(스펙 v0.19.0): 동시성 슬롯을 소비하지 않으며, 투입 대기 중인 스레드를 평범한 `"running"` 항목으로 관찰합니다.

```
multi result do
    thread r: slowWorker()
monitor 100
    PRINT("상태:", result.r.status)   // "running" 또는 "done"
end
```

**감시 쓰레드가 `result`를 보는 방식:** 위 코드에서 monitor 본문은 모든 스레드가 완료된 후(`end`에서)에만 할당되는 `result`를 참조합니다. 각 감시 iteration은 진행 중인 결과 컬렉션을 **캡쳐**하며 시작합니다 — 깊은 복사된 스냅샷이 iteration 스코프에 `resultVar` 이름으로 바인딩됩니다. 캡쳐는 iteration 전체에 걸쳐 일관됩니다 — 본문이 중단되어(`SLEEP`, 블로킹 호출) 그 사이 워커들이 완료되더라도 마찬가지입니다; 다음 iteration이 새로 캡쳐하므로, 감시 쓰레드는 iteration을 거치며 `"running"` 항목이 `"done"`이 되는 것을 봅니다. 보장된 최종 iteration은 완료된 컬렉션을 캡쳐합니다. (스펙 v0.16.0 이전에는 monitor가 라이브 뷰를 읽는 대신 할당이 전면 금지였습니다 — 변경 이력 참고.)

**monitor 전용 스레드 값(스펙 v0.21.0):** 캡쳐는 컬렉션의 각 항목을 genuine Result로
유지하고 `status`/`ok` 필드를 바꾸지 않지만, monitor iteration 동안 복사된 항목의 `value`를
다음 스레드 정보 객체로 바꿔 보여 줍니다:

```
{
    "id": 1,
    "key": "build",
    "functionName": "build_worker",
    "state": "running",
    "progress": "모듈 60개 중 42번째",
    "returnValue": {},
    "shell": {
        "active": true,
        "taskId": "task-1",
        "pid": 1234,
        "status": "running",
        "elapsedMs": 850,
        "exitCode": {},
        "output": "모듈 42 컴파일 중",
        "updated": true,
        "result": {}
    }
}
```

- `state`는 바깥 Result의 `status`를 반복하고, `returnValue`는 캡쳐 시점의 보통 의미론적
  `value`입니다. 따라서 monitor 안의 `UNWRAP(result.build)`는 스레드 정보 객체를 반환하며,
  보통 값은 `result.build.value.returnValue`로 접근합니다.
- `progress`(스펙 v0.45.0)는 워커가 `PROGRESS`에 마지막으로 준 값이고, 한 번도 주지 않았으면
  `{}`입니다. [스레드 진행 상황](#스레드-진행-상황)을 보세요.
- `shell`은 해당 워커가 `SHELL`을 호출하기 전에는 `{}`입니다. 이 값은 호출 이력이 아니라
  관찰 슬롯 하나입니다. 뒤의 순차 `SHELL` 호출이 앞의 값을 대체하며, 마지막 호출은 최종
  monitor iteration에서도 관찰할 수 있습니다.
- `output`은 기본 **1라인 tail**입니다. monitor tail 구문이나 라인 수 옵션은 없습니다. 제한된
  SHELL 출력이 이전 monitor 캡쳐 이후 바뀌었으면 최신 논리 라인(개행으로 아직 끝나지 않은
  부분 라인도 포함)을 담습니다. 바뀌지 않았으면 `""`이고 `updated`는 `false`입니다.
  `updated`를 통해 갱신 없음과 새로 출력된 빈 라인을 구별할 수 있습니다.
- `taskId`, `pid`, `exitCode`, 실행 중 출력은 호스트 기능입니다. 런타임/호스트가 제공할 수 없는
  필드는 `{}`를 사용하며, 나머지 필드와 최종 SHELL Result 계약은 유지됩니다. 표준 JavaScript
  런타임의 SHELL은 스텁이므로 portable 필드는 보고하지만 프로세스 메타데이터는 없습니다.
- 이는 live 컬렉션의 임시 변경이 아니라 투영(projection)입니다. `multi ... end` 뒤에 할당되는
  결과 컬렉션은 보통 Result 형태와 보통 워커 값을 가지며, 스레드 정보 객체는 스크립트 결과나
  호스트 결과 데이터로 새어 나오지 않습니다.

### 스레드 진행 상황

스펙 v0.45.0에서 추가. 결과 컬렉션의 항목은 워커가 끝날 때까지 `"running"`이라고만 말하고, 워커는
다른 스레드가 보는 것을 아무것도 바꿀 수 없어서, 워커가 어디까지 했는지 알릴 방법이 없었습니다.
`PROGRESS(value)`가 그것을 알립니다: 값은 호출한 스레드의 진행 상황으로, 앞의 값을 대신해 보관되고,
블록의 monitor가 워커의 [스레드 정보](#monitor-절)에서 읽습니다.

```
function copy(files) do
    loop i, file in files do
        PROGRESS(i + "/" + LEN(files))
        SLEEP(300)                       // 파일 하나에 드는 일
    end
    return LEN(files)
end

multi result do
    thread photos: copy(["a.jpg", "b.jpg", "c.jpg"])
monitor 400
    PRINT(result.photos.status, result.photos.value.progress)
end
// running 2/3
// running 3/3
// done 3/3
```

- **값은 진행 상황을 가장 잘 말해 주는 것이면 됩니다** — 수, `"2/3"` 같은 문자열,
  `{"done": 2, "of": 3}` 같은 객체. 런타임은 값을 들여다보지 않습니다. `PROGRESS`는 사본을
  보관하므로, 그 뒤에 변수를 바꾼 것은 `PROGRESS`를 다시 부를 때까지 진행 상황이 아닙니다. 인자는
  정확히 하나이고(아니면 `PROGRESS() requires a value argument`) `{}`를 반환합니다.
- **monitor는 워커의 진행 상황을** `result.key.value.progress`로 읽습니다: 워커가 마지막으로 준
  값이고, 한 번도 주지 않았으면 `{}`이며, 워커가 끝난 뒤에도 남아 있습니다. 스크립트의 다른 곳에서는
  읽을 수 없습니다. `multi ... end` 뒤의 항목은 언제나처럼 워커의 반환값을 담고, 워커는 다른 워커의
  변수를 볼 수 없듯이 진행 상황도 볼 수 없습니다.
- **monitor 본문에서 `PROGRESS`는 그 블록을 실행하는 스레드의 진행 상황입니다.** 그 스레드는
  블록에서 기다리고 감시 쓰레드가 대신 지켜보는 것이므로, monitor는 자기가 센 것을 넘겨줄 수
  있습니다 — 그 스레드가 바깥 블록의 워커라면 바깥 블록의 monitor가 그것을 읽습니다:

  ```
  function batch() do
      multi inner do
          thread x: copy(["a.jpg", "b.jpg"])
          thread y: copy(["c.jpg"])
      monitor 200
          ended = 0
          loop key, entry in inner do
              if entry.status != "running" then
                  ended = ended + 1
              end
          end
          PROGRESS(ended + " of " + LEN(inner) + " ended")    // batch를 실행하는 스레드의 진행 상황
      end
      return LEN(inner)
  end
  ```

- **`multi` 블록 밖에서는 메인 스레드의 진행 상황입니다.** 메인 스레드가 실행하는 블록의
  monitor에서도 그렇습니다. 메인 스레드의 진행 상황을 읽는 monitor는 없습니다. 따라서 `PROGRESS`를
  부르는 함수는 직접 호출하든 스레드로 실행하든 똑같이 동작합니다.
- **호스트가 보여 줄 수 있습니다.** 실행의 스레드를 나열하는 호스트는 메인 스레드를 포함해 스레드마다
  진행 상황을 보여 줄 수 있으므로, 스크립트는 출력하지 않고도 실행이 어디까지 왔는지 알릴 수 있습니다.
- `PROGRESS`는 중단되지 않으며, 스레드는 원하는 만큼 자주 불러도 됩니다.

### 스레드 멈추기

스펙 v0.39.0에서 추가되었습니다. 스레드는 같은 `multi` 블록의 다른 스레드를 끝낼 수 있습니다. 작업
하나가 실패하면 그 작업에 기대던 작업은 시작할 필요가 없고, 이미 실행 중인 작업도 끝낼 수 있습니다.
`STOP_THREAD`는 그 스레드가 먼저 함수의 `onstop` 블록에서 정리하게 하고, `KILL_THREAD`는 블록 없이
끝냅니다.

```
function counter() do
    i = 0
    loop true infinite do
        i = i + 1
        SLEEP(1000)
    end
    onstop how do
        PRINT("counted", i, "-", how.message)
        return i
    end
end

function job() do
    SLEEP(3500)
    STOP_THREAD("c")
    return "done"
end

multi result do
    thread c: counter()
    thread j: job()
end
PRINT(result.c.status, result.c.value)   // "counted 4 - Stopped by thread 'j'", 그다음 "stopped 4"
```

**`STOP_THREAD(keys, [reason])`와 `KILL_THREAD(keys, [reason])`**

```
STOP_THREAD("c")
STOP_THREAD(["report", "export"], "disk full")
```

- `keys`는 키 하나나 키 배열입니다(스펙 v0.40.0). 키는 결과 컬렉션의 키로 블록의 스레드를
  가리킵니다: `"c"`, 또는 첫 번째 이름 없는 스레드면 `"#1"`. 키는 문자열이나 정수입니다; 정수는
  `thread 42:`와 `thread $n:`이 만드는 것처럼 그 숫자를 키로 가진 스레드를 가리킵니다.
- 한 번의 호출이 가리키는 스레드는 같은 순간에 멈춥니다. 호출을 루프로 되풀이하는 것은 같지 않습니다:
  두 호출 사이에 다른 스레드가 실행되고, 멈춘 스레드가 비운 자리에 `limit` 아래 기다리던 스레드가
  루프가 닿기 전에 들어갈 수 있습니다 — 그러니 여러 스레드는 배열 하나로 멈춥니다.
- 생략할 수 있는 `reason`은 멈춤의 메시지이며, `PRINT`가 쓰는 대로 씁니다(스펙 v0.40.0). 없으면
  메시지는 누가 스레드를 멈췄는지 말합니다: `Stopped by thread 'k'`(부른 스레드, 자기 자신 포함),
  `Stopped by the monitor`, `Stopped by the host`. 스레드의 `onstop` 블록과 항목 모두 이 메시지를
  담습니다.
- `multi` 워커와 monitor 본문에서 쓸 수 있습니다. 워커는 자신을 시작한 블록의 스레드를 — 자기
  자신도 포함해 — 가리키고, monitor는 자기 블록의 워커를 가리킵니다. 그 밖의 곳 — 메인 스레드,
  메인 스레드가 실행하는 설정 단계, `onerror` 핸들러 — 에서는 런타임 에러입니다:
  `STOP_THREAD() can only be used in a multi worker or monitor`.
- 어느 스레드도 건드리기 전에 모든 키를 확인합니다. 블록의 어떤 스레드도 가리키지 않는 키는 런타임
  에러입니다: `STOP_THREAD() no thread 'x' in this multi block`. 키가 없거나, 빈 배열이거나, 세 번째
  인자가 있어도 에러입니다: `STOP_THREAD() requires a thread key or an array of keys`,
  `STOP_THREAD() requires at least one thread key`, `STOP_THREAD() takes at most 2 arguments`.
- `{}`를 돌려주며 기다리지 않습니다: 호출한 쪽은 계속 실행되고, 각 스레드는 아래처럼 끝납니다.

| 그 스레드가 | `STOP_THREAD` | `KILL_THREAD` |
|---|---|---|
| 이미 끝났으면 | 아무 일도 없음 | 아무 일도 없음 |
| `limit` 아래 차례를 기다리면 | 지금 끝나며 시작하지 않음 | 지금 끝나며 시작하지 않음 |
| 실행 중이면 | 다음 멈춤 지점에서 `onstop` 블록을 거쳐 끝남 | 다음 멈춤 지점에서 끝남 |
| `onstop` 블록을 실행 중이면 | 아무 일도 없음 | 블록이 다음 멈춤 지점에서 끝남 |

- **멈춤 지점.** 스레드는 문장이나 루프 반복이 끝날 때, 또는 기다리는 동안 끝납니다: `SLEEP`은 바로
  끝나고, `SHELL` 명령은 kill됩니다. `HTTP`, 파일 내장 함수, 호스트 함수 호출은 먼저 끝나고, 호출이
  돌아오면 스레드가 끝납니다; 그 호출이 돌려준 값은 버려집니다. 스레드 함수가 끝나는 곳도 멈춤
  지점입니다: 함수가 끝나기 전에 — 스레드 자신이 마지막 문장이나 `return`에서 — 요청한 멈춤은
  스레드를 멈춘 것으로 끝내고, 함수가 돌려준 값은 버려집니다(스펙 v0.40.0).
- **항목**은 `{status: "stopped", ok: false, value: ...}`가 됩니다. 값은 `onstop` 블록이 돌려준
  것입니다; 아무것도 돌려주지 않았거나(`{}`) 블록을 실행하지 않은 스레드 — kill된 스레드, 시작 전에
  멈춘 스레드, 함수에 `onstop`이 없는 스레드 — 는 멈춤의 메시지입니다(스펙 v0.40.0; 전에는 `{}`).
  그래서 `"error"` 항목처럼 항목이 이유를 말합니다. 워커의 에러와 달리 아무것도 보고되지 않고 실행은
  계속됩니다. `otherwise`는 이 항목을 `"error"` 항목처럼 실패로 받고, `err.message`가 그 메시지입니다.
- **자기 `multi` 블록에서 기다리는 스레드**는 멈춤 — `STOP_THREAD` 또는 `KILL_THREAD` — 을 그
  블록의 워커에게 넘기고, 그들이 끝난 뒤 끝납니다. 그들은 같은 이유를 받고, 이유가 없으면 메시지는
  `Stopped because thread 'k' was stopped`입니다. 그 블록의 감시 쓰레드는 늘 그렇듯 마지막
  iteration을 실행하고, 블록의 결과 변수는 설정되지 않습니다.
- **자기 자신.** 자신을 가리킨 워커는 다음 멈춤 지점에서, 즉 그 호출이 든 문장 직후에 끝납니다 —
  그 문장이 함수를 끝내면, 예를 들어 `return STOP_THREAD("me", "giving up")`이나
  `data = load() otherwise return STOP_THREAD("me")`이면, 함수가 끝나는 곳에서 끝나며 `onstop`
  블록은 `return`이 남긴 scope에서 실행됩니다. 내장 함수가 스레드의 함수여도 같습니다:
  `thread a: STOP_THREAD("a")`는 멈춘 것으로 끝납니다. 멈춤을 요청한 문장이 이어서 실패하면 —
  `x = [STOP_THREAD("me"), 1 / 0]` — 멈춤이 없을 때처럼 그 에러로 끝납니다: 에러 전에 멈춤 지점이
  오지 않았습니다.
- **호스트에서.** 호스트도 스크립트 밖에서 같은 방식으로 워커 하나를 멈추거나 kill할 수 있습니다 —
  TeeBox의 스레드 표가 그렇게 합니다. 워커는 위와 똑같이, `onstop` 블록과 항목까지 포함해 끝납니다.
  메인 스레드는 워커가 아니므로, 호스트는 실행 전체를 자기 방식으로 멈춥니다.

**`onstop`**

```
function name(...) do
    ...
    onstop how do
        ...                  // 정리; `return value`가 항목의 값이 됨
    end
end
```

- `onstop 이름 do ... end`는 함수 본문의 마지막 문장이며, 많아야 하나입니다. `onstop`은 한 단어의
  예약어입니다(스펙 v0.40.0; v0.39.0에서는 `on stop`); `on`과 `stop`은 평범한 이름입니다. 그 밖의
  곳에 있는 `onstop`은 로드 시점에 거부됩니다: `'onstop' must come at the end of a function`,
  `A function can have only one 'onstop'`.
- **이름**은 `message`가 멈춤의 메시지인 객체를 받습니다: 멈춤이 준 이유, 또는 누가 스레드를
  멈췄는지(위). 생략할 수 있습니다 — `onstop do ... end`. 이름은 블록이 시작할 때 설정되는 함수의
  지역 변수입니다. 필드는 나중에 추가될 수 있지만 제거되지 않습니다.
- **실행되는 때.** 이 함수가 스레드의 함수 — 그 `thread` 문이 가리키는 함수 — 이고, 함수가 시작된
  뒤 `STOP_THREAD`가 그 스레드를 끝낼 때 블록이 실행됩니다. `KILL_THREAD`는 실행하지 않습니다.
  평소처럼 호출한 함수는 어느 스레드에서든 블록을 실행하지 않고, 함수의 흐름이 블록에 닿아도 아무
  일도 없습니다.
- **보는 것.** 멈춤이 남긴 그대로의 함수 scope에서 실행됩니다: 매개변수와 지금까지 할당된 지역
  변수입니다. 아직 할당되지 않은 지역 변수는 없으므로, 블록이 읽는 것은 작업을 시작하기 전에
  할당해 두세요(위의 `i = 0`). 스레드가 이 함수가 부른 다른 함수 안에 있었다면, 그 호출은 끝났습니다.
- **할 수 있는 것.** 스레드의 코드입니다: 전역은 읽기 전용 스냅샷이고, 기다릴 수 있으며 — `SLEEP`,
  `SHELL` — 함수를 부르고, `otherwise`를 쓰고, 다른 스레드를 멈출 수 있습니다. `return value`가
  항목의 값이 되고, `return`이 없거나 `return {}`이면 항목은 멈춤의 메시지를 담습니다(위). `break`와
  `continue`는 블록 안에 루프가 있어야 합니다.
- **블록 끝내기.** 두 번째 `STOP_THREAD`는 아무것도 바꾸지 않습니다. `KILL_THREAD`는 블록을 끝내고,
  항목의 값은 멈춤의 메시지 — 블록이 실행되던 `STOP_THREAD`의 메시지 — 입니다. 블록이 끝나는 곳도
  멈춤 지점이어서, 블록이 스스로 요청한 `KILL_THREAD`도 — `return [KILL_THREAD("me"), 5]`처럼
  `return` 안에서라도 — 같은 방식으로 블록을 끝냅니다: 돌려준 값은 버려집니다. 블록 안의 에러는
  블록을 끝내고 `[THREAD ERROR] ...`로 보고됩니다; 항목은 `"stopped"`로 남고, 값은 멈춤의
  메시지입니다.
- **`finally`가 아닙니다.** return하거나 에러로 끝나는 스레드는 블록을 실행하지 않습니다.
- **실행 전체의 멈춤** — 호스트의 시간 제한, 사용자의 Stop, 디버거의 Quit — 은 어떤 `onstop`
  블록도 실행하지 않습니다: 전처럼 모든 스레드를 바로 끝내며, 블록을 실행 중인 스레드도 마찬가지입니다.
- 블록 안의 `debug` 문과 breakpoint는 다른 워커 코드에서처럼 동작합니다.

### 순차적 Multi 블록

여러 `multi` 블록을 연결하여 결과를 전달할 수 있습니다:

```
multi r1 do
    thread a: compute(10)
end

multi r2 do
    thread b: compute(r1.a.value)
end
```

### SLEEP

`SLEEP(milliseconds)`은 다른 스레드를 차단하지 않고 현재 스레드를 일시 중지합니다:

```
function slow_worker() do
    SLEEP(500)
    return "done"
end
```

`multi` 블록 내에서 실행되는 함수에서만 의미가 있습니다.

### 블로킹과 중단

내장 함수는 **런타임 프리미티브**입니다 — 런타임 또는 호스트가 제공하는 것이지, ProperTee로 작성된 것이 아닙니다. 그중 일부는 **중단(suspend)** 합니다: 기다려야 하는 호출 — `SLEEP`, `SHELL`/`SHELL_CTX`, `HTTP`/`HTTP_GET`/`HTTP_POST`, 파일 I/O 내장 함수(`FILE_LINES` 배열 읽기 포함), 그리고 호스트가 등록한 비동기 외부 함수 — 은 호출한 스레드만 일시 정지시키고, 대기가 끝날 때까지 형제 스레드에 양보합니다. `await` 같은 표시는 없습니다: 중단은 구문의 성질이 아니라 호출의 성질이며, 어떤 함수든 이들을 호출함으로써 전이적으로 중단할 수 있습니다.

`SLEEP`은 단지 가장 작은 중단 프리미티브(순수 타이머)일 뿐입니다. 스크립트는 다른 방법으로 중단할 수 없습니다 — 대기 추상화는 `SLEEP` *위에 합성*합니다:

```
// SLEEP으로 만든 폴링 대기
function wait_until(flag_file) do
    loop not FILE_EXISTS(flag_file) infinite do
        SLEEP(100)
    end
end
```

호스트는 자신만의 중단 프리미티브를 만들 수 있습니다: 비동기 외부 함수는 중단하는 내장 함수와 같은 계약을 받습니다 — 호출한 스레드는 중단되고, 형제들은 계속 실행되며, 결과는 Result 객체로 전달됩니다.

## 내장 함수

모든 내장 함수 이름은 대문자이며, 전부-대문자 네임스페이스는 내장·호스트 함수용으로 예약되어 있습니다 — 스크립트는 그런 이름을 정의할 수 없습니다 ([예약된 함수 이름](#예약된-함수-이름) 참고).

### 출력

| 함수 | 설명 |
|---|---|
| `PRINT(args...)` | 값들을 공백으로 구분하여 출력. `{}`를 반환. |
| `PRINTF(format, values...)` | `format`과 값들로 만든 한 줄을 출력 — `PRINT(FORMAT(format, values...))`가 출력하는 그대로 (스펙 v0.30.0). `{}`를 반환. [서식 출력](#서식-출력) 참고. |

#### 서식 출력

`FORMAT(format, values...)`는 `format` 안의 자리 표시를 차례로 다음 값으로 바꾼 문자열을 반환합니다
(스펙 v0.30.0). `PRINTF(format, values...)`는 그 문자열을 `PRINT`처럼 한 줄로 출력하고 `{}`를
반환합니다. C의 `printf`와 달리 줄을 끝냅니다. 자리 표시에는 수를 어떤 모양으로 쓸지 그린
[숫자 모양](#숫자-모양)을 넣을 수 있습니다 — `0.00`, `#,##0`처럼 스프레드시트의 숫자 서식과 같은
기호입니다(스펙 v0.31.0).

```
PRINTF("{}개, 평균 {0.00}점", 3, 3.4)          // 3개, 평균 3.40점
PRINTF("합계: {#,##0}원", 1234567)              // 합계: 1,234,567원
PRINTF("진행률 {0.0%}", 0.4567)                 // 진행률 45.7%
line = FORMAT("주문번호 {00000}", 42)           // "주문번호 00042"
```

| 자리 표시 | 뜻 |
|---|---|
| `{}` | 다음 값을 `PRINT`가 보여 주는 그대로 — 문자열은 따옴표 없이, 배열과 객체는 `PRINT`가 쓰는 표기로. |
| `{모양}` | 다음 값(수)을 그 [숫자 모양](#숫자-모양)대로 — `{0.00}`, `{#,##0}`. `TEXT(값, "모양")`이 반환하는 글자와 같습니다. |
| `{{`, `}}` | 글자 `{`, `}`. |

중괄호 안에는 그 밖의 것을 쓰지 않습니다. 공백도, `{1}` 같은 위치도 쓰지 않습니다 — `{1}`은 모양
`{0}`과 헷갈리기 때문입니다. `{total}` 같은 이름은 지금은 에러이므로, 나중 버전이 기존 스크립트의
동작을 바꾸지 않고 여기에 뜻을 줄 수 있습니다. 값을 열에 맞춰 늘어놓으려면
[`ALIGN_LEFT`, `ALIGN_RIGHT`, `ALIGN_CENTER`](#글자-정렬)를 씁니다.

서식은 값을 쓰기 전에 전체를 검사하며, 에러는 이 순서로 보고됩니다 — 세 가지 잘못된 서식은 왼쪽부터
나오는 순서대로:

| 경우 | 에러 |
|---|---|
| `format` 없음 | `FORMAT() missing argument 1` |
| `format`이 문자열이 아님 | `FORMAT() requires a string format` |
| `{}`도 숫자 모양도 아닌 자리 표시 — `{:.2f}`, `{1}`, `{x}`, `{ 0.00 }` | `FORMAT() invalid format: {:.2f}` |
| 뒤에 `}`가 없는 `{` | `FORMAT() invalid format: unclosed {` |
| 자리 표시 밖에 있으면서 `}}`도 아닌 `}` | `FORMAT() invalid format: unmatched }` |
| 값이 자리 표시보다 많거나 적음 | `FORMAT() format has 2 placeholders, got 3 values` |
| 모양 자리 표시에 수가 아닌 값 | `FORMAT() {0.00} requires a number, got string` |

`PRINTF`는 같은 에러를 자기 이름으로 보고하고 — `PRINTF() invalid format: {x}` — 스펙 v0.37.0부터
모든 런타임 에러처럼 호출 위치를 붙입니다.

#### 숫자 모양

숫자 모양은 수를 어떤 글자로 쓸지 그린 것입니다. 스프레드시트의 숫자 서식 — 엑셀의 사용자 지정 표시
형식과 `TEXT` 함수 — 과 같은 기호를 쓰므로 모양이 결과를 닮습니다(스펙 v0.31.0). `TEXT(n, 모양)`은 수
하나를 이렇게 쓰고, 서식의 `{모양}` 자리 표시는 다음 값을 이렇게 씁니다.

| 기호 | 뜻 |
|---|---|
| `0` | 숫자 한 자리. 그 자리에 쓸 숫자가 없으면 `0`을 씀 |
| `#` | 숫자 한 자리. 그 자리에 쓸 숫자가 있을 때만 씀 |
| `.` | 소수점. 뒤에 오는 `0`과 `#`가 소수 자리 |
| `,` | 정수 부분에 있으면 세 자리마다 쉼표로 나눔 |
| `%` | 맨 끝에만. 100을 곱해서 쓰고 뒤에 `%`를 붙임 |

| 수 | 모양 | 결과 |
|---|---|---|
| `3.14159` | `0.00` | `3.14` |
| `3.4` | `0.00` | `3.40` |
| `1234567.891` | `#,##0.00` | `1,234,567.89` |
| `87.6` | `0` | `88` |
| `7` | `000` | `007` |
| `0.4567` | `0.0%` | `45.7%` |
| `3.5`, `3` | `0.##` | `3.5`, `3` |

- **반올림**은 `ROUND`와 같습니다: `PRINT`가 보여 주는 숫자를 모양의 소수 자리까지 반올림하고, 동점은
  0에서 먼 쪽으로 보냅니다([자릿수 반올림](#자릿수-반올림)). `1.005`에 `0.00`은 `1.01`, `-2.5`에
  `0`은 `-3`, `9.995`에 `0.00`은 `10.00`입니다.
- **정수 부분은 자르지 않습니다.** `0`의 개수는 최소 자릿수일 뿐이어서 `1234`에 `000`은 `1234`이고,
  정수 부분은 적어도 한 자리를 씁니다: `0.5`에 `#.##`은 `0.5`입니다. 0은 부호 뒤에 채우고 — `-7`에
  `000`은 `-007` — `,`가 있으면 채운 0도 다른 숫자와 함께 나눕니다: `7`에 `0,000`은 `0,007`입니다.
- **소수 부분의 `#`** 자리에서는 끝의 0을 지웁니다: `0.0#`에 `3.1`은 `3.1`, `3`은 `3.0`입니다. 소수
  자리가 모두 지워지면 소수점도 쓰지 않습니다.
- **`%`**는 보이는 숫자의 소수점을 두 자리 옮기므로 오차가 없습니다: `0.145`에 `0%`는 `15%`입니다.
  이진값에 100을 곱하면 14.499999999999998이 됩니다.
- 0으로 반올림된 수에는 부호를 붙이지 않습니다: `-0.004`에 `0.00`은 `0.00`입니다. 큰 수도 지수 표기
  없이 끝까지 씁니다: `1e21`에 `#,##0`은 `1,000,000,000,000,000,000,000`입니다.
- 정수 부분은 `#`들 다음에 `0`들을 쓰고, 쉼표는 두 기호 사이에만 넣습니다 — 맨 앞이나 맨 끝, 두 개
  연속은 안 됩니다. 소수 부분은 `0`들 다음에 `#`들을 씁니다. 정확히는 정규식
  `(#(,?#)*(,?0)*|0(,?0)*)(\.(0+#*|#+))?%?`에 맞는 것이 모양입니다. 그 밖의 것은 모양이 아닙니다 —
  다른 글자, `0#`, `0.#0`, `0.`, `.00`, `,0`, `0,`, `0,,0`.

숫자 모양은 스프레드시트 숫자 서식에서 수를 쓰는 부분만 가져오고, 엑셀에서 헷갈리는 동작은 다르게
합니다:

- `3`에 `0.##`은 엑셀의 `3.`이 아니라 `3`이고, `0.5`에 `#.##`은 `.5`가 아니라 `0.5`입니다.
- 엑셀이 1000으로 나누는 데 쓰는 끝의 쉼표(`#,##0,`)는 모양이 아닙니다.
- 모양에는 글자(`#,##0"원"`), 음수용 구역(`0;-0`), 색, 날짜가 없습니다. 글자는 자리 표시 바깥에
  씁니다: `{#,##0}원`.
- 수가 아닌 값은 `"3.4"` 같은 숫자 글자라도 에러입니다. 엑셀의 `TEXT`는 숫자 글자를 수로 바꾸고 다른
  글자는 그대로 돌려주지만, `5 == "5"`가 `false`이듯 ProperTee는 값을 조용히 바꾸지 않습니다.

`TEXT`는 수보다 모양을 먼저 검사합니다:

| 경우 | 에러 |
|---|---|
| 인자가 빠짐 | `TEXT() missing argument 2` |
| 세 번째 인자 | `TEXT() takes at most 2 arguments` |
| `pattern`이 문자열이 아님 | `TEXT() requires a string pattern` |
| `pattern`이 숫자 모양이 아님 | `TEXT() invalid pattern: '0.0.0'` |
| `n`이 수가 아님 | `TEXT() requires a number, got string` |

#### 글자 정렬

`ALIGN_LEFT(value, width)`, `ALIGN_RIGHT(value, width)`, `ALIGN_CENTER(value, width)`는 값을
`PRINT`가 보여 주는 글자로 쓰고 `width` 칸이 될 때까지 공백을 채웁니다. 문서 편집기의 왼쪽·오른쪽·가운데
정렬과 같은 뜻입니다(스펙 v0.31.0). 너비보다 긴 글자는 자르지 않고, 가운데 정렬에서 남는 한 칸은
오른쪽에 둡니다. `width`는 0부터 999까지의 정수입니다.

```
loop row in [["사과", 3, 1500], ["배", 12, 25000], ["apple", 100, 1234567]] do
    PRINT(ALIGN_LEFT(row.1, 6), ALIGN_RIGHT(row.2, 3), ALIGN_RIGHT(TEXT(row.3, "#,##0"), 9))
end
// 사과     3     1,500
// 배      12    25,000
// apple  100 1,234,567
```

너비는 **화면 칸**으로 셉니다. 그래서 한글이나 한자가 든 표도 터미널에서 줄이 맞습니다. 코드
포인트마다 따로 세며, 아래 규칙 중 먼저 맞는 것을 따릅니다:

- 결합 문자와 서식 문자(General_Category Mn, Me, Cf)는 0칸이고, 앞 글자와 한 음절로 합쳐지는 한글
  중성·종성 자모(U+1160–U+11FF, U+D7B0–U+D7FF)도 0칸입니다. U+3099처럼 넓은 글자이기도 한 결합
  문자도 0칸입니다.
- 유니코드 East_Asian_Width가 W 또는 F인 글자 — 한글 음절, 한자, 가나, 전각 문자, 대부분의 이모지 —
  는 2칸이고, U+3400–U+4DBF, U+4E00–U+9FFF, U+F900–U+FAFF, U+20000–U+2FFFD, U+30000–U+3FFFD의 코드
  포인트도 2칸입니다.
- 나머지 코드 포인트는 1칸입니다. 짝 없는 서로게이트(`SUBSTRING("😀", 1, 1)`)도 1칸입니다.

표는 유니코드 16.0이고, 모든 런타임이 똑같이 세도록 고정했습니다. 코드 포인트를 따로 세므로 이모지
시퀀스는 터미널이 그리는 폭과 다를 수 있습니다: `❤️`(U+2764 U+FE0F)는 1칸, `👨‍👩‍👧` 같은 가족
이모지는 6칸으로 셉니다. `LEN`은 UTF-16 코드 단위로 세므로 다릅니다: `LEN("사과")`는 2이지만
`ALIGN_LEFT("사과", 6)`은 공백을 두 개 붙입니다. 화면에서 열이 실제로 맞는지는 글꼴에도 달려
있습니다 — 터미널은 한글 음절을 두 칸으로 그리지만, 고정폭 글꼴에 한글이 없는 웹 페이지는 그렇지
않을 수 있습니다.

| 경우 | 에러 |
|---|---|
| 인자가 빠짐 | `ALIGN_LEFT() missing argument 2` |
| 세 번째 인자 | `ALIGN_LEFT() takes at most 2 arguments` |
| `width`가 0부터 999까지의 정수가 아님 | `ALIGN_LEFT() width must be an integer from 0 to 999` |

세 번째 인자는 지금은 에러이므로, 나중 버전이 기존 스크립트의 동작을 바꾸지 않고 채울 글자를 고르는
인자를 더할 수 있습니다.

### 수학

| 함수 | 설명 |
|---|---|
| `SUM(args...)` | 주어진 수의 합. 각 인자는 수이거나 수의 배열입니다. 스프레드시트의 `SUM(A1:A10)`이 범위를 받듯이: `SUM(prices)`, `SUM(prices, 5)` (스펙 v0.36.0). `SUM()`과 `SUM([])`은 `0`. |
| `MAX(args...)` | 같은 방식으로 받은 수 중 가장 큰 수: `MAX(sizes)`, `MAX(0, sizes)`. 수가 하나도 없으면 — `MAX()`, `MAX([])` — 런타임 에러. |
| `MIN(args...)` | 같은 방식으로 받은 수 중 가장 작은 수: `MIN(prices)`. |
| `ABS(n)` | 절대값 |
| `ROUND(n, [digits])` | 반올림 — 가까운 쪽으로, 동점은 0에서 먼 쪽: `ROUND(2.5)` → `3`, `ROUND(-2.5)` → `-3` |
| `FLOOR(n, [digits])` | 내림 — −∞ 쪽으로 |
| `CEIL(n, [digits])` | 올림 — +∞ 쪽으로 |
| `TRUNC(n, [digits])` | 버림 — 0 쪽으로, 자릿수를 잘라 냄 (스펙 v0.30.0) |
| `RANDOM()` | 0.0 (포함) ~ 1.0 (미포함) 사이의 랜덤 소수 |
| `RANDOM(min, max)` | `min` ~ `max` (양쪽 포함) 사이의 랜덤 정수이고, 모든 정수가 같은 확률로 나옵니다. 둘 다 [정수 범위](#정수-범위-스펙-v0130-v0330에서-확대) 안의 정수여야 하고(`2.0` 같은 정합 소수도 됨), `min`이 `max`보다 클 수 없습니다. |

`ROUND`, `FLOOR`, `CEIL`, `TRUNC`는 `digits`가 없으면 정수를 반환하고, 있으면 그만큼의 소수 자릿수를
남깁니다 — [자릿수 반올림](#자릿수-반올림) 참고.

`SUM`, `MAX`, `MIN`, `ABS`, `ROUND`, `FLOOR`, `CEIL`, `TRUNC`는 수를 받습니다: 수가 아닌 값은
에러이고 — `SUM("a", 1)` → `SUM() requires numeric arguments` — `MAX`와 `MIN`은 수가 하나 이상
필요합니다: `MAX() requires at least one number`. `SUM`, `MAX`, `MIN`은 수의 배열도 받으므로(스펙
v0.36.0), 조건에 맞는 것 중 가장 작은 값은 먼저 모은 뒤 구합니다:

```
inStock = []
loop item in items do
    if item.stock > 0 then
        inStock = PUSH(inStock, item.price)
    end
end
cheapest = MIN(inStock)       // 재고가 하나도 없으면 에러
```

지금까지의 최솟값을 들고 도는 루프는 첫 원소 `best = prices.1`에서 시작합니다. 목록이 비어 있으면
지어낸 값을 남기지 않고 실패합니다. 값이 아니라 항목 자체 — 가격이 아니라 가장 싼 상품 — 는
`SORT_BY(items, "price").1`입니다.

단일 인자 형태 `RANDOM(max)`는 **v0.7.0에서 제거**되었습니다 — 배타적 상한이 포함 규약인 2-인자 형태와 충돌했기 때문입니다. 단일 인자 호출은 런타임 에러이며, 기존 의미가 필요하면 `RANDOM(0, max - 1)`을 사용하세요.

#### 자릿수 반올림

`ROUND`, `FLOOR`, `CEIL`, `TRUNC`는 선택 인자 `digits`를 받습니다: 남길 소수 자릿수입니다(스펙
v0.30.0). `0`이면 소수를 남기지 않고, 음수면 십·백 자리 등으로 반올림합니다.

| 함수 | `3.48`, `1` | `-3.48`, `1` |
|---|---|---|
| `ROUND` — 가까운 쪽 | `3.5` | `-3.5` |
| `FLOOR` — −∞ 쪽 | `3.4` | `-3.5` |
| `CEIL` — +∞ 쪽 | `3.5` | `-3.4` |
| `TRUNC` — 0 쪽 | `3.4` | `-3.4` |

```
PRINT(ROUND(1234.5, -2), CEIL(1201, -2))    // 1200 1300
PRINT(TRUNC(3.48, 1), TRUNC(-3.9))          // 3.4 -3
```

**보이는 숫자를 반올림합니다.** `n`을 `PRINT`가 보여 주는 십진수 — 왕복하는 최단 자릿수
([숫자 표시](#숫자-표시-스펙-v0140)) — 로 읽고, 그 십진수를 `digits`가 가리키는 자리에서
반올림합니다. 결과는 반올림한 십진수에 가장 가까운 수이므로, 그 십진수의 유효숫자가 15자리
이하이면 `PRINT`는 정확히 그것을 보여 줍니다.

```
PRINT(FLOOR(0.29, 2), FLOOR(4.35, 2))       // 0.29 4.35
PRINT(ROUND(1.005, 2), ROUND(2.675, 2))     // 1.01 2.68
PRINT(ROUND(10 / 3, 2))                     // 3.33
PRINT(CEIL(0.1 + 0.2, 1))                   // 0.4 — 0.1 + 0.2는 0.30000000000000004로 보임
```

짧은 소수 대부분은 그 뒤의 이진값이 조금 크거나 작습니다 — `0.29`에 가장 가까운 double은
0.28999…입니다. 그래서 이진값을 반올림하면 어떤 수는 한 칸 내려가거나 올라가며, 100을 곱해
반올림하는 방법이 그렇습니다: `FLOOR(0.29 * 100) / 100`은 `0.28`입니다. 보이는 숫자를 반올림하면
이런 일이 없고, 모든 런타임에서 결과가 같습니다.

**동점.** 보이는 숫자가 정확히 중간이면 `ROUND`는 `digits`가 있든 없든 0에서 먼 쪽으로 갑니다.
그래서 `ROUND(-x, d)`는 언제나 `-ROUND(x, d)`입니다: `ROUND(2.5)` → `3`, `ROUND(-2.5)` → `-3`,
`ROUND(1.005, 2)` → `1.01`, `ROUND(-1.005, 2)` → `-1.01`. v0.29.0까지는 동점이 +∞ 쪽으로 가서
`ROUND(-2.5)`가 `-2`였습니다.

**결과.** `digits`가 없으면 결과는 정수이고, [정수 범위](#정수-범위-스펙-v0130-v0330에서-확대)를 벗어나면 종전대로
`Integer overflow` 에러입니다. `digits`를 주면 — `0`이어도 — 소수이고 오버플로하지 않습니다:
`ROUND(10000000000000000.7)`은 에러, `ROUND(10000000000000000.7, 0)`은 `10000000000000000`입니다.
정합 결과는 소수부 없이 보입니다
(`ROUND(3.0, 2)` → `3`). 끝자리 0을 보여 주려면 [`TEXT`](#숫자-모양)를 쓰세요: `TEXT(3.0, "0.00")` → `"3.00"`.

- `digits`는 정수여야 합니다. 정수가 필요한 다른 자리처럼 `2.0` 같은 정합 소수도 받습니다. 어떤
  정수든 됩니다. 수의 마지막 자리보다 아래인 자리는 아무것도 바꾸지 않고(`ROUND(3.48, 400)` →
  `3.48`), 첫 자리보다 위인 자리는 `0`이나 그 자리의 한 단위를 남깁니다(`ROUND(3.48, -5)` → `0`,
  `CEIL(3.48, -5)` → `100000`).
- 표현할 수 없을 만큼 큰 결과는 산술처럼 에러입니다:
  `CEIL(TO_NUMBER("1.7976931348623157e308"), -308)`은 `Number overflow`로 실패합니다(스펙
  v0.36.0, 전에는 `Infinity`).
- 0인 결과에는 부호가 없습니다: `CEIL(-0.001, 2)` → `0`.

| 경우 | 에러 |
|---|---|
| 인자 없음 | `ROUND() missing argument 1` |
| `n`이 수가 아님 | `ROUND() requires numeric arguments` |
| `digits`가 정수가 아님 | `ROUND() digits must be an integer` |
| 인자가 셋 이상 | `ROUND() takes at most 2 arguments` |

세 번째 인자는 무시되지 않고 에러입니다: v0.29.0까지 이 함수들은 두 번째 인자를 조용히 버렸기
때문에 `ROUND(3.48, 1)`이 `3`이었습니다.

### 타입 변환

| 함수 | 설명 |
|---|---|
| `TO_NUMBER(s)` | 10진수 표기 문자열을 숫자로 변환 — 정확한 문법은 [아래](#숫자-텍스트) (스펙 v0.25.0). 그 밖의 텍스트는 런타임 에러. |
| `TO_STRING(v)` | 모든 값을 문자열 표현으로 변환 |

#### 숫자 텍스트

`TO_NUMBER`는 정확히 **10진수 표기**만 받습니다 (스펙 v0.25.0). 앞뒤 [공백](#공백)은 무시하며,
공백은 `TRIM`이 제거하는 6개 문자와 같습니다. 10진수 표기는 다음 순서로 이루어집니다:

- 생략 가능한 부호 `+` 또는 `-`
- 숫자와 생략 가능한 소수부 — `42`, `3.14`, `5.` — 또는 소수부만 — `.5`
- 생략 가능한 지수: `e` 또는 `E`, 생략 가능한 부호, 숫자 — `1e3`, `2.5E-4`

숫자는 ASCII 숫자 `0`–`9`이며 앞자리 0은 허용됩니다(`"007"` → `7`). 그 밖에는 변환되지
않습니다: 16진수·8진수·2진수(`"0x10"`, `"0o17"`, `"0b101"`), 타입 접미사(`"1f"`, `"1.5d"`),
`"Infinity"`와 `"NaN"`, 자릿수 구분자(`"1_000"`, `"1,000"`), ASCII가 아닌 숫자(`"１２"`), 표기
중간의 공백(`"- 5"`), 빈 텍스트나 공백뿐인 텍스트가 모두 해당합니다.

- **정수와 소수**: `.`, `e`, `E`가 없고 값이 정수 범위에 드는 표기는 정수이고, 나머지 표기는 모두
  소수입니다 — `"5.0"`, `"1e3"`, `"9007199254740992"` ([숫자 표현](#숫자-표현) 참고).
- **반올림**: 소수는 가장 가까운 배정밀도 값이 되므로 정밀도를 넘는 자릿수는 반올림되고,
  표현할 수 없을 만큼 작은 크기는 `0`이 됩니다(`"1e-999"` → `0`).
- **범위**: 표현할 수 없을 만큼 큰 표기(`"1e999"`)는 런타임 에러입니다 — `TO_NUMBER`는
  무한대를 만들지 않습니다.

| 인자 | 에러 |
|---|---|
| 문자열이 아님 | `TO_NUMBER() requires a string argument` |
| 10진수 표기가 아님 | `TO_NUMBER() cannot convert 'x' to number` |
| 표현할 수 없을 만큼 큼 | `TO_NUMBER() value out of range: 'x'` |

`x`는 앞뒤 공백까지 포함해 받은 인자 그대로입니다.

### 타입

| 함수 | 설명 |
|---|---|
| `TYPE_OF(v)` | 타입 이름 반환: `"number"`, `"string"`, `"boolean"`, `"array"`, `"object"`. `TYPE_OF(null)`은 `"object"`입니다([`null`은 빈 객체입니다](#null은-빈-객체입니다)); 스펙 v0.41.0 전에는 `"null"`이었습니다. |

### 문자열 함수

| 함수 | 설명 |
|---|---|
| `LEN(s)` | 문자열, 배열 또는 객체의 길이 (항목 수). 다른 타입은 런타임 에러. |
| `UPPERCASE(s)` | 대문자로 변환 |
| `LOWERCASE(s)` | 소문자로 변환 |
| `TRIM(s)` | 앞뒤 공백 제거 — 공백은 [아래](#공백)에 정의한 ASCII 문자 6개 (스펙 v0.24.0). |
| `SUBSTRING(s, start, [length])` | `s`의 위치 `start`(1-기반)부터 최대 `length`글자. `length` 생략 시 `s` 끝까지. `start`는 1 이상의 정수, `length`는 0 이상의 정수여야 하며 아니면 런타임 에러입니다(스펙 v0.34.0): `SUBSTRING("hello", 0, 3)`은 무엇을 뜻했는지 짐작하지 않고 실패합니다. 끝을 넘으면 그만큼 덜 나올 뿐입니다: `SUBSTRING("hello", 4, 10)` → `"lo"`, `SUBSTRING("hello", 6)` → `""`. |
| `SPLIT(s, delimiter)` | `s`를 리터럴 `delimiter`(정규식 아님)가 나타나는 모든 위치에서 분리. 발생 위치는 왼쪽부터 겹치지 않게 찾음 — `SPLIT("aaa", "aa")` → `["", "a"]`. 앞·중간·뒤의 빈 문자열까지 **모든** 필드를 유지하므로 `SPLIT(",a,,b,", ",")` → `["", "a", "", "b", ""]`, `SPLIT("", ",")` → `[""]`이고 `JOIN(SPLIT(s, d), d) == s`가 항상 성립. 빈 `delimiter`는 런타임 에러 (스펙 v0.24.0) — 문자 단위 분리는 `CHARS` 사용. |
| `WORDS(s)` | `s`를 공백으로 구분된 단어 배열로 분리 (스펙 v0.24.0). 연속된 [공백](#공백)을 하나의 구분으로 보고 앞뒤 공백은 무시하므로 빈 문자열 원소가 생기지 않음 — `WORDS("    test 1  2")` → `["test", "1", "2"]`. 빈 문자열이나 공백뿐인 `s` → `[]`. |
| `JOIN(arr, [separator])` | 배열 요소를 문자열로 합침. 기본 구분자는 `""`. |
| `CHARS(s)` | 문자열을 단일 문자 배열로 분리 |
| `CONTAINS(s, sub)` | 문자열 `s`가 부분 문자열 `sub`를 포함하면 `true` 반환. 첫 인자로 배열도 받습니다 — [배열 함수](#배열-함수) 참고. |
| `STARTS_WITH(s, prefix)` | `s`가 `prefix`로 시작하면 `true` 반환 |
| `ENDS_WITH(s, suffix)` | `s`가 `suffix`로 끝나면 `true` 반환 |
| `FIND(s, sub)` | `s`에서 `sub`가 나타나는 **모든** 1-기반 위치의 배열. 오름차순이며 겹치는 발생도 포함 — `FIND("aaa", "aa")` → `[1, 2]`; 발생 없으면 `[]`. 리터럴 문자열 매치, 정규식 아님 (스펙 v0.17.0). 빈 `sub`는 런타임 에러. |
| `FIND_FIRST(s, sub)` | `s`에서 `sub`의 첫 발생 위치(1-기반), 없으면 `0` (스펙 v0.17.0). 항상 `FIND(s, sub)`의 첫 요소와 같음. 빈 `sub`는 런타임 에러. |
| `FIND_LAST(s, sub)` | `s`에서 `sub`의 마지막 발생 위치(1-기반), 없으면 `0` (스펙 v0.17.0). 항상 `FIND(s, sub)`의 마지막 요소와 같음. 빈 `sub`는 런타임 에러. |
| `MATCHES(s, pattern)` | 정규식 `pattern`이 `s`의 어디에든 매치하면 `true` 반환 |
| `REGEX_FIND(s, pattern)` | `s`에서 정규식 `pattern`의 첫 매치를 [매치 객체](#정규식) `{match, position, groups, named}`로 반환. 매치가 없으면 `{}` (스펙 v0.29.0). |
| `REGEX_FIND_ALL(s, pattern)` | `s`에서 `pattern`의 모든 매치를 왼쪽부터 겹치지 않게 찾아 매치 객체의 배열로 반환. 매치가 없으면 `[]` (스펙 v0.29.0). |
| `REPLACE(s, target, replacement)` | `target`의 모든 발생을 `replacement`로 치환. 리터럴 문자열 매치 (정규식 아님). |
| `FORMAT(format, values...)` | `format`의 `{}`·`{모양}` 자리 표시를 차례로 다음 값으로 바꾼 문자열 — `FORMAT("{0.00}원", 3.4)` → `"3.40원"` (스펙 v0.30.0, 숫자 모양은 v0.31.0부터). [서식 출력](#서식-출력) 참고. |
| `TEXT(n, pattern)` | 수 `n`을 [숫자 모양](#숫자-모양)대로 쓴 문자열 — `TEXT(1234.5, "#,##0.00")` → `"1,234.50"` (스펙 v0.31.0). |
| `ALIGN_LEFT(value, width)` | 값을 `PRINT`가 보여 주는 글자로 쓰고 오른쪽에 공백을 채워 `width` 화면 칸으로 맞춤. 한글 음절은 2칸 — `ALIGN_LEFT("ab", 4)` → `"ab  "` (스펙 v0.31.0). [글자 정렬](#글자-정렬) 참고. |
| `ALIGN_RIGHT(value, width)` | 같은 방식으로 왼쪽에 채움 — `ALIGN_RIGHT(42, 5)` → `"   42"` (스펙 v0.31.0). |
| `ALIGN_CENTER(value, width)` | 같은 방식으로 양쪽에 채우고 남는 한 칸은 오른쪽에 — `ALIGN_CENTER("ab", 5)` → `" ab  "` (스펙 v0.31.0). |

#### 공백

`TRIM`과 `WORDS`에서 공백은 정확히 ASCII 문자 6개입니다 (스펙 v0.24.0): 스페이스(U+0020),
탭 `\t`(U+0009), 줄바꿈 `\n`(U+000A), 수직 탭(U+000B), 폼 피드(U+000C), 캐리지 리턴
`\r`(U+000D). 그 밖의 문자는 공백이 아닙니다 — no-break space U+00A0, 나머지 제어 문자, 나머지
유니코드 공백, BOM U+FEFF 모두 해당하지 않으므로 두 함수는 모든 런타임에서 똑같이 동작합니다.
`TO_NUMBER`도 표기 앞뒤에서 같은 6개 문자를 무시합니다 (스펙 v0.25.0).

`SPLIT(s, " ")`과 `WORDS(s)`는 용도가 다릅니다. `SPLIT`은 빈 필드를 모두 유지하는 무손실 필드
분리(CSV류 데이터에 필요한 동작)이고, `WORDS`는 텍스트를 단어로 나누며 빈 문자열을 만들지
않습니다.

#### 정규식

`MATCHES`, `REGEX_FIND`, `REGEX_FIND_ALL`은 정규식을 받습니다. 올바르지 않은 패턴은 그 패턴을 밝히는
런타임 에러입니다 — `REGEX_FIND() invalid regex pattern: ([a-z]`. 매치가 없는 것은 에러가 아닙니다.

`REGEX_FIND`와 `REGEX_FIND_ALL`은 각 매치를 **매치 객체**(스펙 v0.29.0)로 나타냅니다. 필드는 다음 네
개이며 이 순서입니다:

| 필드 | 값 |
|---|---|
| `match` | 패턴 전체가 매치한 텍스트. |
| `position` | `match`가 시작하는 1-기반 위치. `LEN`, `SUBSTRING`, `FIND`와 같은 방식으로 셉니다. `s` 끝의 빈 매치는 `LEN(s) + 1`에 있습니다. |
| `groups` | 캡처 그룹을 순서대로 담은 배열 — `groups.N`이 그룹 N입니다. 이름 붙은 그룹도 번호가 있어 여기에도 들어갑니다. 매치에 참여하지 않은 그룹은 `{}`, 그룹이 없는 패턴은 `[]`입니다. |
| `named` | 이름 붙은 그룹 `(?<name>…)`을 패턴에 나온 순서대로 이름으로 담은 객체. 매치에 참여하지 않은 그룹은 `{}`, 이름 붙은 그룹이 없는 패턴은 `{}`입니다. |

```
m = REGEX_FIND("2024-01-15", "(?<year>[0-9]{4})-(?<month>[0-9]{2})")
PRINT(m.match, m.position)          // 2024-01 1
PRINT(m.groups.1, m.named.month)    // 2024 01
PRINT(REGEX_FIND("abc", "x") == {}) // true
```

`SUBSTRING(s, m.position, LEN(m.match)) == m.match`는 항상 성립하며, `name`이라는 이름의 그룹이 그룹
N이면 `m.groups.N == m.named.name`도 성립합니다.

`REGEX_FIND_ALL`은 `s`의 처음부터 찾습니다. 그다음 검색은 앞 매치가 끝난 곳에서, 앞 매치가 빈
매치였으면 한 위치 뒤에서 시작합니다. 따라서 매치는 겹치지 않으며, 빈 문자열에 매치될 수 있는 패턴도
끝납니다: `REGEX_FIND_ALL("aaa", "aa")`는 매치가 하나입니다 — 겹치는 위치까지 세는 문자열 검색
`FIND("aaa", "aa")`(`[1, 2]`)와 다릅니다 — 그리고 `REGEX_FIND_ALL("baaac", "a*")`는 1의 `""`, 2의
`"aaa"`, 5의 `""`, 6의 `""`를 찾습니다. `^`는 `s`의 맨 앞에서만 매치되며, 나중 검색이 시작되는
위치에서는 매치되지 않습니다. 매치가 있으면 `REGEX_FIND(s, p) == REGEX_FIND_ALL(s, p).1`입니다.

```
loop m in REGEX_FIND_ALL("2026-10-22 2027-01-05", "(?<year>[0-9]{4})-(?<month>[0-9]{2})") do
    PRINT(m.position, m.named.year, m.named.month)
end
// 1 2026 10
// 12 2027 01
```

**패턴 문법.** 패턴은 런타임 자체의 정규식 엔진이 읽습니다 — Java 런타임은 `java.util.regex`,
JavaScript 런타임은 플래그 없는 ECMAScript `RegExp`. 문자 클래스, 수량자, 그룹, 선택(`|`), `^`, `$`,
`\b`, 전방·후방 탐색, 이름 붙은 그룹, 역참조 `\1`·`\k<name>`은 두 런타임에서 똑같이 읽힙니다. 그룹
이름은 ASCII 영문자로 시작해 ASCII 영문자와 숫자만 쓰고, 한 이름은 한 번만 씁니다: `first_name` 같은
이름과, 다른 선택지 안이라도 두 번 쓴 이름은 Java 런타임이 거부하지만 JavaScript는 둘 다 받아들입니다.

위치와 길이는 두 런타임 모두 UTF-16 코드 단위로 셉니다. `LEN`, `SUBSTRING`, `FIND`와 같으며 이모지
하나는 2입니다. **기본 다국어 평면(BMP) 밖의 문자** — 대부분의 이모지, 일부 한자 확장 문자 — 는 다르게
매치됩니다: Java 런타임은 이런 문자를 `.`, `[^…]` 등에서 한 글자로 읽고, JavaScript 런타임은 두 반쪽을
각각 한 글자로 읽습니다. `REGEX_FIND("😀!", ".")`는 Java에서 이모지 전체(`LEN(m.match)`는 2)에,
JavaScript에서 그 반쪽(1)에 매치되며, `REGEX_FIND_ALL`은 찾는 매치 개수가 달라질 수 있습니다. 두
런타임에서 똑같이 동작해야 하는 스크립트는 이런 텍스트에 `.`이나 부정 클래스를 쓰지 말고 문자를 직접
적어야 합니다.

그 밖에 알려진 차이: Java의 `$`는 끝 줄바꿈 바로 앞에서도 매치되므로 `REGEX_FIND("a\n", "a$")`는
Java에서만 매치됩니다. `a{`는 JavaScript에서 문자 그대로, Java에서는 올바르지 않은 패턴입니다. 소유
수량자 `a++`와 `(?i)` 같은 인라인 플래그는 Java에만 있고 JavaScript에서는 올바르지 않은 패턴입니다.
`\A`와 `\Z`는 Java에서 입력의 처음과 끝이지만 JavaScript에서는 글자 `A`와 `Z`로 읽힙니다.

### 배열 함수

| 함수 | 설명 |
|---|---|
| `PUSH(arr, values...)` | 값이 추가된 새 배열 반환. 원본 변경 없음. |
| `POP(arr)` | 마지막 요소가 제거된 새 배열 반환. 원본 변경 없음. |
| `CONCAT(arrs...)` | 모든 입력 배열을 연결한 새 배열 반환 |
| `SLICE(arr, start, [count])` | `start`(1-기반)부터 최대 `count`개 요소의 부분 배열 반환. `count` 생략 시 배열 끝까지. `SUBSTRING`·`READ_LINES`와 동일한 start+count 규약: `start`는 1 이상의 정수, `count`는 0 이상의 정수여야 하고(스펙 v0.34.0), 끝을 넘으면 요소가 그만큼 적을 뿐입니다. |
| `SORT(arr)` | 오름차순 정렬된 새 배열 반환. 모든 요소가 같은 타입(숫자 또는 문자열)이어야 합니다. 문자열은 [문자열의 순서](#문자열의-순서)를 따릅니다. |
| `SORT_DESC(arr)` | 내림차순 정렬된 새 배열 반환. `SORT`와 동일한 타입 제한. |
| `SORT_BY(arr, key)` | 주어진 키로 오름차순 정렬된 객체 배열 반환. 숫자는 값으로, 문자열은 [문자열의 순서](#문자열의-순서)로 비교합니다. |
| `SORT_BY_DESC(arr, key)` | 주어진 키로 내림차순 정렬된 객체 배열 반환. |
| `REVERSE(arr)` | 요소 순서가 반전된 새 배열 반환. 타입 제한 없음. |
| `CONTAINS(arr, item)` | `item`이 `arr`의 요소이면 `true` 반환 (스펙 v0.15.0). 요소 비교는 `==` — 값 기반이고 객체/배열은 깊은 비교(`CONTAINS([{"a":1}], {"a":1})` → `true`), 타입이 다르면 엄격히 불일치(`CONTAINS([1,2], "2")` → `false`). 위의 문자열 부분검색 `CONTAINS`와 같은 빌트인이며 첫 인자의 타입으로 디스패치됩니다. |

#### 문자열의 순서

`SORT`, `SORT_DESC`, `SORT_BY`, `SORT_BY_DESC`는 문자열을 **문자 코드** 순서로 놓습니다. 숫자, 영어
대문자, 영어 소문자, 악센트가 붙은 글자와 다른 문자의 순서이고, 기호와 문장 부호는 그 사이사이에
들어갑니다. 한글은 가나다순입니다. 이 순서는 언어 설정과 관계없이 어느 컴퓨터에서나 같습니다.
`LIST_DIR`과 `LIST_DIR_NAMES`도 이름을 이 순서로 나열합니다.

```
names = ["banana", "나비", "Cherry", "apple", "가지", "10"]
PRINT(SORT(names))    // [ '10', 'Cherry', 'apple', 'banana', '가지', '나비' ]
```

- **대문자는 모두 소문자보다 앞에 옵니다.** 대소문자를 구분하지 않고 정렬하려면 문자열마다 소문자로 바꾼
  키를 붙이고 그 키로 정렬합니다:

  ```
  rows = []
  loop name in names do
      rows = PUSH(rows, {"name": name, "key": LOWERCASE(name)})
  end
  loop row in SORT_BY(rows, "key") do
      PRINT(row.name)    // 10, apple, banana, Cherry, 가지, 나비
  end
  ```

- **문자열 안의 숫자는 수가 아니라 문자입니다.** `"item10"`은 `"item2"`보다, `"10"`은 `"2"`보다 앞에
  옵니다. 숫자는 값으로 정렬합니다: `SORT([10, 2])`는 `[2, 10]`입니다.
- 처음으로 다른 문자가 순서를 정합니다. 다른 문자열의 앞부분과 같은 문자열이 먼저 옵니다: `"app"`,
  `"apple"`. 여기서 문자는 `LEN`이 세는 단위, 곧 UTF-16 코드 단위입니다.

### 객체 함수

| 함수 | 설명 |
|---|---|
| `HAS_KEY(obj, key, ...)` | `obj`에 `key`가 있으면 `true`, 없으면 `false` 반환. 키를 더 주면 중첩된 데이터 안으로 하나씩 차례로 따라가며, 모두 있을 때만 `true`입니다(스펙 v0.38.0). `obj`는 객체나 배열, 키는 문자열이나 정수여야 합니다. [없을 수도 있는 데이터](#없을-수도-있는-데이터) 참고. |
| `GET(obj, key, ...)` | `HAS_KEY`가 묻는 것을 읽습니다(스펙 v0.38.0). Result 반환: 있으면 그 자리에 있는 것 — 숫자, 문자열, 객체, 배열 등 어떤 값이든 — 을 담은 `ok`, 없으면 `error`. [없을 수도 있는 데이터](#없을-수도-있는-데이터) 참고. |
| `KEYS(obj)` | 객체의 키를 삽입 순서대로 배열로 반환. `obj`는 객체여야 합니다. |
| `VALUES(obj)` | 객체의 값을 삽입 순서대로 배열로 반환. |
| `ENTRIES(obj)` | `{"key": k, "value": v}` 객체들의 배열을 삽입 순서대로 반환. |
| `MERGE(obj1, obj2)` | 두 객체를 병합한 새 객체 반환. 키 충돌 시 `obj2` 우선. |
| `REMOVE_KEY(obj, key)` | 지정한 키를 제거한 새 객체 반환. 키 부재 시 에러 없음. |

#### 없을 수도 있는 데이터

없는 멤버를 읽으면 런타임 에러이고, 숫자·불리언의 멤버를 읽는 것도 그렇습니다. 밖에서 온
데이터 — JSON 파일, HTTP 응답 — 에는 어떤 레코드에는 있고 다음 레코드에는 없는 멤버가, 여러 단계
아래에 흔히 있습니다. `HAS_KEY`는 먼저 물어보고, `GET`은 읽은 뒤 읽을 수 있었는지를
알려 줍니다(스펙 v0.38.0):

```
a = {"b": {"c": 1}, "users": [{"name": "Alice"}]}

HAS_KEY(a, "b", "c")                    // true
HAS_KEY(a, "b", "c", "d")               // false: c에는 숫자가 있고, 숫자에는 멤버가 없음
HAS_KEY(a, "b", "x", "d")               // false: b에 x가 없음
HAS_KEY(a, "users", 1, "name")          // true
HAS_KEY(a, "users", 2, "name")          // false: 두 번째 user가 없음

c = GET(a, "b", "c") otherwise 0        // 1
d = GET(a, "b", "c", "d") otherwise 0   // 0
b = GET(a, "b") otherwise {}            // { "c": 1 }: 객체나 배열은 통째로 돌아옴
```

둘 다 `obj`에서 시작해 키마다 한 단계씩 따라갑니다:

- **문자열 키**는 객체의 멤버를 가리킵니다.
- **정수 키**는 1부터 센 배열의 위치입니다. 객체에서는 `obj.1`처럼 그 숫자가 이름인 멤버를
  가리킵니다.
- **단계가 없는 경우**는 객체에 그런 멤버가 없을 때, 배열에 그런 위치가 없을 때, 문자열 키가
  배열을 만났을 때, 그리고 도달한 값이 객체도 배열도 아닐 때입니다. 문자열 안으로는 들어가지
  않습니다: `a.name.1`은 문자 하나지만 `GET(a, "name", 1)`은 없는 것입니다.
- **`null`이나 `{}`를 담은 멤버는 있는 것입니다.** 묻는 것은 멤버가 있느냐이지, 무엇을 담고
  있느냐가 아닙니다.

`HAS_KEY`는 모든 단계가 있으면 `true`입니다. `GET`은 genuine Result를 돌려줍니다: 마지막 단계가
도달한 것을 담은 `ok`, 또는 처음으로 없는 단계를 알리는 메시지를 담은 `error`입니다. 그 자리는
[`JSON_PARSE`가 위치를 쓰는 방식](#수와-json)으로 씁니다:

```
res = GET(a, "b", "c", "d")
PRINT(res.ok, res.value)                    // false GET() b.c.d does not exist
PRINT(GET(a, "users", 2, "name").value)     // GET() users.2 does not exist
```

돌아온 것은 다른 값과 같은 값입니다: 그것을 바꿔도 `a`는 바뀌지 않습니다. Result이므로
[`otherwise`](#otherwise)로 fallback — 값, `continue`, 블록 — 을 줄 수 있고, 반드시 있어야 하는
값은 `UNWRAP(GET(...))`으로 읽습니다.

인자 자체는 데이터가 아니므로, 잘못된 인자는 다른 내장 함수처럼 런타임 에러입니다:

- `obj`는 객체나 배열이어야 합니다: `GET() argument must be an object or an array`. 파싱하지 않은
  JSON 텍스트는 이렇게 첫 실행에서 드러납니다.
- 키는 문자열이나 정수여야 합니다: `GET() keys must be strings or integers`.
- 키는 하나 이상 있어야 합니다.

### Result와 에러 승격

스펙 v0.10.0에서 추가. 의미론은 [Genuine Result와 `FAIL`, `UNWRAP`](#genuine-result와-fail-unwrap)을, `otherwise`·`onerror`와 함께 쓰는 `UNWRAP`은 [실패 다루기](#실패-다루기)를 참고하세요 (스펙 v0.37.0).

| 함수 | 설명 |
|---|---|
| `FAIL(message)` | 호출 지점에서 `message`로 런타임 에러를 발생시킵니다 (비문자열은 `TO_STRING`으로 코어션). 스크립트는 여느 런타임 에러와 동일하게 종료됩니다 — `Runtime Error at line L:C: <message>`; `multi` 스레드 안에서는 해당 스레드만 실패합니다 (`{status: "error"}`로 수집). 반환하지 않습니다. |
| `UNWRAP(res[, message])` | `res`가 `ok`가 true인 genuine Result면 `res.value`로 평가됩니다. `ok`가 false면 (`"running"` 포함) `TO_STRING(res.value)`로 런타임 에러를 발생시킵니다 — 두 번째 인자가 있으면 `message + ": "` 접두. genuine Result가 아닌 값은 런타임 에러입니다 (`UNWRAP() requires a Result`). |
| `OK([value])` | genuine Result `{status: "done", ok: true, value: value}`를 생성합니다. 인자 생략 시 `value`는 `{}`. |
| `ERR([value])` | genuine Result `{status: "error", ok: false, value: value}`를 생성합니다. 인자 생략 시 `value`는 `{}`. `value`는 어떤 타입이든 가능합니다 (HTTP 에러 Result처럼 구조화된 에러 허용). |
| `IS_RESULT(x)` | `x`가 genuine Result(런타임 생성 또는 `OK`/`ERR` 생성)면 `true`, 아니면 `false`. 어떤 값이든 받으며 에러를 내지 않습니다. |

### 환경 변수

| 함수 | 설명 |
|---|---|
| `ENV(name)` | 환경 변수 읽기. 미설정 시 `{}` 반환. |
| `ENV(name, default)` | 환경 변수 읽기 (기본값 제공). 미설정 시 `default` 반환. |

### JSON

| 함수 | 설명 |
|---|---|
| `JSON_PARSE(s)` | JSON 문자열 파싱. Result 반환: 성공 시 `ok`와 파싱된 값, 잘못된 JSON([JSON 글](#json-글))이나 표현할 수 없을 만큼 큰 수([아래](#수와-json), 스펙 v0.35.0)면 `error`. JSON `null`은 `null`로 보존 — 빈 객체를 `null`로 적은 것입니다([`null`은 빈 객체입니다](#null은-빈-객체입니다)); 스펙 v0.7.0까지는 `{}`로 정규화했습니다. |
| `JSON_FORMAT(v)` | 모든 값을 JSON 문자열로 변환. `null`은 `null`로 직렬화되어 `JSON_PARSE`/`JSON_FORMAT`이 무손실로 왕복합니다. 수는 유한하므로 모든 수를 쓸 수 있습니다([아래](#수와-json)). |

#### JSON 글

`JSON_PARSE`와 `READ_JSON_FILE`은 RFC 8259가 정한 JSON만 읽고, 그 밖의 글은 잘못된 JSON입니다(스펙
v0.35.0):

- 수는 선택적인 `-`, 그다음 `0`이나 `0`으로 시작하지 않는 숫자들, 그다음 선택적인 소수부(`.`와
  숫자 하나 이상)와 선택적인 지수부(`e`나 `E`, 선택적인 부호, 숫자 하나 이상)입니다. `01`, `.5`,
  `1.`, `+1`, `1e`는 수가 아니고, `Infinity`와 `NaN`도 아닙니다.
- 토큰 사이의 공백은 스페이스, 탭, 줄바꿈(LF), 캐리지 리턴(CR)뿐입니다. (`READ_JSON_FILE`은
  앞머리의 UTF-8 BOM도 무시합니다.)
- 문자열에는 제어 문자(U+0000–U+001F)를 그대로 넣을 수 없고 `\t`나 `\u0009` 같은 이스케이프로
  씁니다. `\u` 뒤에는 정확히 16진 숫자 네 개가 옵니다.
- 중첩은 1000단계까지입니다. 한 단계 더 깊으면
  `Invalid JSON: nested more than 1000 levels deep at position 1000`으로 실패합니다. 위치는 너무
  깊어지는 괄호의 위치이고, JSON 리더들이 세듯 0부터 셉니다.

잘못된 JSON은 `Invalid JSON: `으로 시작하는 메시지의 에러 Result가 됩니다. 중첩 메시지를 빼면, 나머지
문구는 런타임마다 다릅니다.

#### 수와 JSON

수는 유한하므로(스펙 v0.36.0) JSON은 스크립트가 가진 모든 수를 쓸 수 있습니다. 읽을 때는 틈이 하나
있습니다: `1e999`처럼 표현할 수 없을 만큼 큰 수는 올바른 JSON이지만 어떤 수로도 담을 수 없으므로,
`JSON_PARSE`와 `READ_JSON_FILE`은 첫 번째 그런 수와 그 위치를 알리는 에러 Result를
돌려줍니다(스펙 v0.35.0):

```
res = JSON_PARSE("{\"rows\": [{\"size\": 1}, {\"size\": 1e999}]}")
PRINT(res.ok, res.value)
// false JSON_PARSE() value.rows.2.size is a number too large to represent
```

- 위치는 `value`에서 시작해, 스크립트가 값에 닿을 방식대로 한 단계씩 내려갑니다. 배열 위치는
  1부터 셉니다.
- 평범한 이름인 키 — ASCII 영문자나 `_`로 시작하고 ASCII 영문자·숫자·`_`만 있는 키 — 는 그대로
  씁니다. 다른 키는 JSON이 문자열을 쓰듯 큰따옴표로 감쌉니다: `value."unit price"`, `value."2"`,
  `value."합계"`.

`1e-999`처럼 표현할 수 없을 만큼 작은 수는 `0`으로, 정수 범위 밖의 정수는 가장 가까운 소수로 읽습니다.
`TO_NUMBER`와 같습니다.

v0.36.0 전에는 수의 범위를 넘는 소수 산술이 `Infinity`, `-Infinity`, `NaN`을 만들었고, JSON에는 이
수들을 쓸 방법도 없습니다. v0.32.0부터 `JSON_FORMAT`, `WRITE_JSON_FILE`, HTTP 요청 본문은 이런 수에서
실패했습니다(`JSON_FORMAT() value.rows.2.rate is Infinity, which JSON cannot represent`). 이제
스크립트는 이런 수를 만들 수 없습니다.

### 파일 I/O

| 함수 | 설명 |
|---|---|
| `FILE_EXISTS(path)` | 파일 또는 디렉터리가 존재하면 `true` 반환. |
| `FILE_INFO(path)` | Result 반환: `ok`와 `{type, size, modified}` — `size`는 바이트, `modified`는 에포크 밀리초이며 둘 다 정수 — 미존재 시 `error`. |
| `READ_LINES(path, [start], [count], [encoding])` | 파일에서 라인 읽기. `start`는 1-기반 (기본 1). `count`는 읽을 라인 수 제한. Result와 문자열 배열 반환. `encoding`은 파일이 UTF-8이 아닐 때 그 인코딩의 이름 (스펙 v0.43.0, [파일 인코딩](#파일-인코딩)); 언제나 마지막 인자이므로 `READ_LINES(path, "EUC-KR")`은 모든 줄을 읽음. 파일 전체를 한 줄씩 처리하려면 `FILE_LINES`가 더 간단. |
| `FILE_LINES(path, [encoding])` | 파일의 줄들을 문자열 배열로 반환 (스펙 v0.26.0) — Result가 아닌 일반 배열: 읽을 수 없는 파일은 런타임 에러. 파일은 배열이 쓰이는 만큼만 읽으므로 크기와 상관없이 루프로 처리할 수 있음; [파일을 한 줄씩 처리하기](#파일을-한-줄씩-처리하기) 참고. `encoding`은 파일이 UTF-8이 아닐 때 그 인코딩의 이름 (스펙 v0.43.0, [파일 인코딩](#파일-인코딩)). |
| `READ_FILE(path, [encoding])` | 파일 전체를 하나의 문자열로 읽기 (스펙 v0.18.0). Result 반환: 파일 내용(내용 그대로; UTF-8 또는 `encoding`이 가리키는 인코딩 — 스펙 v0.43.0, [파일 인코딩](#파일-인코딩))이면 `ok`, 읽기 실패면 `error`. `WRITE_FILE`의 대응 함수; 큰 파일에는 `FILE_LINES`를 사용. |
| `READ_JSON_FILE(path)` | JSON 파일을 읽어서 한 번에 파싱 (스펙 v0.18.0). Result 반환: 파싱된 값(객체·배열·스칼라 — `JSON_PARSE`와 동일한 변환)이면 `ok`, 읽기 실패나 잘못된 JSON, 표현할 수 없을 만큼 큰 수면 `error`(`READ_JSON_FILE() value.size is a number too large to represent`, 스펙 v0.35.0). 선행 UTF-8 BOM은 무시. `READ_LINES` + `JOIN` + `JSON_PARSE` 관용구를 대체. |
| `WRITE_FILE(path, content, [encoding])` | 파일에 문자열 쓰기 (덮어쓰기). UTF-8로, 또는 `encoding`이 가리키는 인코딩으로 씀 (스펙 v0.43.0, [파일 인코딩](#파일-인코딩)). Result 반환. |
| `WRITE_LINES(path, lines, [encoding])` | 문자열 배열의 각 요소를 줄 단위로 쓰기 (각 줄 뒤에 줄바꿈). UTF-8로, 또는 `encoding`이 가리키는 인코딩으로 씀 (스펙 v0.43.0). Result 반환. |
| `WRITE_JSON_FILE(path, value)` | `value`를 JSON으로 직렬화 — `JSON_FORMAT`과 동일한 출력 — 해서 뒤에 줄바꿈 하나를 붙여 파일에 쓰기(덮어쓰기) (스펙 v0.18.0). Result 반환: 성공 시 `{}`와 `ok`. `READ_JSON_FILE`의 대응 함수: 왕복은 일급 `null`을 포함해 무손실. |
| `APPEND_FILE(path, content, [encoding])` | 파일에 문자열 추가. UTF-8로, 또는 `encoding`이 가리키는 인코딩으로 씀 (스펙 v0.43.0). Result 반환. |
| `MKDIR(path)` | 디렉터리 생성 (부모 포함). Result 반환. |
| `LIST_DIR(path, [pattern], [options])` | 디렉터리 항목 목록. Result와 `{name, type, size}` 객체 배열 반환. 이름순 정렬. `type`은 `"dir"`, `"file"`, `"link"` 중 하나; `pattern`을 주면 이름이 그 패턴에 맞는 항목만 남김. 예: `"*.csv"` (스펙 v0.27.0). 여러 패턴 중 하나에 맞는 항목을 남기려면 `"*.png, *.jpg"` (스펙 v0.42.0). `options`는 나열할 종류와 숨김 항목 포함 여부를 정함. 예: `{"type": "file", "hidden": true}`. 주지 않으면 숨김 항목은 빠짐 (스펙 v0.46.0). [디렉터리 나열하기](#디렉터리-나열하기) 참고. |
| `LIST_DIR_NAMES(path, [pattern], [options])` | 각 항목의 이름과 그 항목 자체의 종류를 이름순으로 정렬된 `{name, type}` 객체 배열로 반환 (스펙 v0.28.0; v0.27.0에서는 이름만). Result 반환. 링크를 따라가지 않으므로 — 링크는 모두 `"link"` — 항목이 아주 많거나 링크가 많은 디렉터리에서 `LIST_DIR`보다 훨씬 빠름. [디렉터리 나열하기](#디렉터리-나열하기) 참고. |
| `DELETE_FILE(path)` | 단일 파일 삭제. 디렉터리는 거부. Result 반환. |

```
// 라인 쓰기와 읽기
WRITE_LINES("/data/output.csv", ["name,age", "Alice,30", "Bob,25"])
res = READ_LINES("/data/output.csv", 2, 1)    // 헤더 건너뛰고 1줄 읽기
PRINT(res.value.1)                              // "Alice,30"

// 대용량 파일 순회: FILE_LINES는 루프가 진행되는 만큼 읽음
loop line in FILE_LINES("/data/big.log") infinite do
    if CONTAINS(line, "ERROR") then
        PRINT(line)
    end
end

// 디렉터리 작업
MKDIR("/data/reports/2024")
res = LIST_DIR("/data/reports")
loop entry in res.value do
    PRINT(entry.name, entry.type)
end

// CSV 파일만, 링크는 따라가지 않고
loop entry in UNWRAP(LIST_DIR_NAMES("/data/reports", "*.csv")) do
    PRINT(entry.name, entry.type)
end
```

#### 파일을 한 줄씩 처리하기

`FILE_LINES(path)`는 파일의 줄들을 평범한 문자열 배열로 반환합니다 — `UNWRAP(READ_LINES(path))`가
주는 것과 같은 배열이며, 차이는 두 가지뿐입니다: 읽을 수 없는 파일은 error Result가 아니라
런타임 에러이고, 선행 UTF-8 BOM(byte-order mark)은 제거됩니다. `FILE_LINES(path, encoding)`은
UTF-8이 아닌 파일을 읽습니다([파일 인코딩](#파일-인코딩)).

```
lines = FILE_LINES("/data/users.csv")
PRINT(LEN(lines), lines.1)
loop n, line in lines infinite do
    if n == 1 then continue end        // 헤더
    PRINT(n, line)
end
```

다른 점은 파일을 *언제* 읽느냐입니다: 호출 시점이 아니라 배열이 쓰일 때, 그 쓰임에 필요한 만큼만
읽습니다. 배열을 도는 루프는 파일을 조각 단위로 읽으면서 현재 줄만 유지하고, `LEN`은 줄을 보관하지
않고 세기만 하므로, 파일 크기와 상관없이 루프로 처리할 수 있습니다 — 큰 파일을 처리하는 방법은
이것입니다. 배열을 복사해도(할당, 인자, 반환값, 스레드 스냅샷, 루프가 도는 복사본) 파일에서 읽는 것은
없습니다.

배열을 **통째로** 쓰면 — 요소(`lines.3`), `SLICE`, `SORT`, `JOIN`, `PRINT`, `JSON_FORMAT`, `==`,
요소 할당, 외부 함수에 전달, 스크립트 결과로 반환 — 먼저 파일 전체를 메모리로 읽습니다. 호스트의
통째 사용 상한(기본 64 MB)보다 큰 파일이면 런타임 에러입니다: `FILE_LINES() '/data/big.log' is too
large to use as a whole (494 MB, the limit is 64 MB) — go through it with a loop: loop line in ...
do`. 상한 아래에서는 다른 배열과 똑같이 동작합니다.

배열은 **호출 시점의 파일**입니다:

- 그 뒤에 파일에 추가된 줄은 배열의 일부가 아닙니다 — 루프는 그 줄을 보지 않으므로, 아직 쓰이고
  있는 파일(실시간 로그)을 안전하게 읽을 수 있고, 루프 중인 파일에 추가해도 루프가 길어지지
  않습니다.
- 그 밖의 변경 — 잘림, 다시 쓰기, 교체, 삭제 — 이 있으면, 런타임이 그 파일을 읽으려 할 때 섞인
  내용을 내놓는 대신 런타임 에러로 실패합니다(`FILE_LINES() cannot read '...': it was modified after
  FILE_LINES() was called — call FILE_LINES() again`; 런타임이 구분할 수 있으면 `truncated` /
  `rewritten` / `deleted`). 런타임은 파일 크기, 수정 시각, 내용 표본을 호출 시점과 비교하므로 이
  셋이 모두 같은 변경은 알아채지 못합니다.
- `multi` 블록의 다른 스레드가 같은 파일에 쓰는 것은 읽기와 동기화되지 않습니다 — 모든 파일 내장
  함수와 같습니다.

그 밖의 규칙:

- 줄은 `\n`, `\r\n`, `\r`에서 끝나며 줄 끝 문자는 줄에 포함되지 않습니다. 줄 끝 문자 없이 끝나는
  마지막 줄도 한 줄이고, 끝의 줄 끝 문자가 빈 줄을 하나 더 만들지는 않습니다. 빈 파일은 줄이
  없습니다.
- 존재하지 않거나, 디렉터리이거나, 열 수 없는 파일은 호출 시점의 런타임 에러입니다
  (`FILE_LINES() cannot read '/data/users.csv': no such file`). 파일의 인코딩으로 읽을 수 없는
  줄(`line 3 is not valid UTF-8`)과 호스트의 줄 길이 상한(기본 16 MB)을 넘는 줄은 그 줄에 도달했을
  때의 런타임 에러이며 — 루프는 그 앞의 줄들을 이미 처리한 뒤입니다.
- 파일 읽기는 다른 파일 내장 함수처럼 호출한 스레드를 중단시킵니다([블로킹과
  중단](#블로킹과-중단)); 파일을 도는 `multi` 워커가 형제 스레드를 멈추지 않습니다.
- 루프 반복 상한은 다른 배열과 똑같이 적용됩니다: 1000줄을 넘으면 `infinite`가 필요합니다.

#### 파일 인코딩

텍스트 파일은 UTF-8로 읽고 씁니다. 다른 인코딩의 파일 — 오래된 시스템이 쓴 파일이나 그런 시스템이
읽을 파일 — 은 마지막 인자로 그 인코딩의 이름을 주어 읽고 씁니다 (스펙 v0.43.0):

```
text = UNWRAP(READ_FILE("/data/legacy.txt", "EUC-KR"))
WRITE_FILE("/data/legacy.txt", REPLACE(text, "2024", "2025"), "EUC-KR")   // 쓰여 있던 인코딩 그대로
WRITE_FILE("/data/legacy.utf8.txt", text)                                 // 또는 UTF-8로

loop line in FILE_LINES("/data/legacy.csv", "CP949") infinite do
    APPEND_FILE("/data/out.csv", line + "\r\n", "CP949")
end
```

`READ_FILE`, `READ_LINES`, `FILE_LINES`, `WRITE_FILE`, `WRITE_LINES`, `APPEND_FILE`이 받습니다.
`READ_LINES`에서는 `start`와 `count`가 있든 없든 마지막 인자입니다: `READ_LINES(path, "EUC-KR")`,
`READ_LINES(path, 2, 10, "EUC-KR")`. 스크립트 안의 문자열은 어느 파일에서 왔든 그냥 텍스트입니다.
인코딩은 파일의 바이트를 텍스트로 읽는 방법과 텍스트를 바이트로 쓰는 방법만 정하므로, 파일을 한
인코딩으로 읽어 다른 인코딩으로 쓰면 변환됩니다. `READ_JSON_FILE`과 `WRITE_JSON_FILE`은 인코딩을
받지 않습니다. JSON은 UTF-8이기 때문이며, UTF-8이 아닌 JSON 파일은
`JSON_PARSE(UNWRAP(READ_FILE(path, "EUC-KR")))`로 읽습니다.

어느 런타임에서나 인코딩은 다음 여섯입니다. 두 이름 중 어느 것으로든, 대소문자를 가리지 않고 씁니다:

| 인코딩 | 다른 이름 | |
|---|---|---|
| `UTF-8` | `UTF8` | 기본값. 이름을 써도 달라지는 것은 없습니다. |
| `US-ASCII` | `ASCII` | 7비트 ASCII. 127을 넘는 바이트는 유효하지 않습니다. |
| `ISO-8859-1` | `LATIN1` | Latin-1: 바이트 하나가 그 번호의 문자(U+0000~U+00FF)입니다. 어떤 파일이든 이 인코딩으로는 유효하고, 읽은 것을 쓰면 바이트 그대로 돌아가므로, 인코딩을 모르거나 섞여 있는 파일에도 씁니다. |
| `windows-1252` | `CP1252` | Windows가 쓰는 서유럽 텍스트. 비워 둔 다섯 바이트(0x81, 0x8D, 0x8F, 0x90, 0x9D)는 유효하지 않습니다. |
| `EUC-KR` | | 한국어: KS X 1001. ASCII 밖의 문자는 0xA1~0xFE 범위의 바이트 둘입니다. |
| `CP949` | `MS949` | Windows가 쓰는 한국어: `EUC-KR`에 `EUC-KR`에 없는 한글 음절을 더한 것입니다. `EUC-KR`로 유효하지 않은 한국어 파일은 대개 이 인코딩입니다. |

목록은 닫혀 있습니다 (스펙 v0.44.0): 모든 런타임이 이 여섯 인코딩을 이 열한 이름으로 받고, 어떤
런타임도 다른 인코딩이나 이 인코딩들의 다른 이름을 받지 않습니다 — 런타임이 올라가 있는 플랫폼이 알고
있을 `Shift_JIS`나 `GBK`도, `latin-1`이나 `euckr`도 받지 않습니다. 그래서 인코딩의 이름을 쓴
스크립트는 어느 런타임에서나 똑같이 실행되고, 같은 파일은 어디서나 같은 텍스트입니다. 그 밖의 이름은
error Result `READ_FILE() unsupported encoding 'UTF-16'`이고 — `FILE_LINES`에서는 같은 메시지의
런타임 에러 — 아무것도 읽거나 쓰지 않습니다.

여섯 모두 ASCII 텍스트를 ASCII와 같은 바이트로 씁니다. 그래야 파일을 디코딩하기 전에 줄로 나눌 수
있습니다. `UTF-16`과 `UTF-32`는 그렇지 않습니다. 목록에 없는 인코딩의 파일도 `ISO-8859-1`로는 바이트
그대로 읽고 다시 쓸 수 있습니다. 다만 그 파일의 텍스트로 읽을 수는 없습니다.

도중에 바뀌거나 빠지는 것은 없습니다:

- **읽기**: 파일의 바이트가 그 인코딩으로 유효하지 않으면 실패하고, 메시지가 유효하지 않은 첫 줄을
  알려 줍니다: `READ_FILE() cannot read '/data/legacy.txt': line 3 is not valid EUC-KR`. 인코딩
  이름은 스크립트가 쓴 그대로 나옵니다. `READ_FILE`과 `READ_LINES`에서는 error Result이고 —
  `READ_LINES`는 돌려주는 줄만 봅니다 — `FILE_LINES`에서는 그 줄에 도달했을 때의 런타임 에러입니다.
  UTF-8도 이름을 썼든 안 썼든 마찬가지입니다(`line 3 is not valid UTF-8`): 다른 인코딩의 파일이
  깨진 UTF-8로 읽히는 일은 없습니다.
- **쓰기**: 텍스트에 그 인코딩으로 쓸 수 없는 문자가 있으면 실패하고, 메시지가 그런 첫 문자를
  알려 줍니다: `WRITE_FILE() cannot write '/data/out.txt': '한' (U+D55C) is not in ISO-8859-1`.
  아무것도 쓰지 않습니다 — 파일은 그대로이고, `APPEND_FILE`도 아무것도 덧붙이지 않습니다.

그 밖의 규칙:

- 줄은 어느 인코딩에서나 `\n`, `\r\n`, `\r`에서 끝나고, `WRITE_LINES`는 각 줄을 `\n`으로 끝냅니다.
  `\r\n` 줄로 된 파일은 `READ_FILE`과 `WRITE_FILE`을 거쳐도 그대로이고, `READ_LINES`와
  `FILE_LINES`는 줄 끝 문자를 뺀 줄을 줍니다.
- BOM(byte-order mark)은 UTF-8에만 있습니다: `FILE_LINES`와 `READ_JSON_FILE`은 UTF-8에서만 BOM을
  버리고, 다른 인코딩에서는 같은 세 바이트가 다른 바이트처럼 문자입니다.
- `FILE_INFO`와 `LIST_DIR`의 `size`는 바이트 수이므로, 같은 텍스트라도 인코딩에 따라 크기가
  다릅니다: `"한글"`은 UTF-8로 여섯 바이트, `EUC-KR`로 네 바이트입니다.

#### 디렉터리 나열하기

`LIST_DIR(path)`는 디렉터리의 항목을 이름순으로 나열하며, 각 항목은 `{name, type, size}`입니다. 숨김
항목 — 이름이 점으로 시작하는 항목 — 은 [옵션](#나열-옵션)으로 요청하지 않으면 빠지고(스펙
v0.46.0), `.`과 `..`은 언제나 빠집니다.

- `type`은 디렉터리면 `"dir"`, 그 밖에는 `"file"`입니다.
- 심볼릭 링크는 따라갑니다: 파일을 가리키는 링크는 가리키는 파일의 크기와 함께 `"file"`로,
  디렉터리를 가리키는 링크는 `"dir"`로 나열됩니다. 따라갈 수 없는 링크 — 가리키는 대상이 없거나
  접근할 수 없거나, 링크끼리 서로를 가리키는 경우 — 는 호출을 실패시키지 않고 type `"link"`로
  나열되므로, 깨진 링크 하나가 디렉터리의 나머지를 가리지 않습니다(스펙 v0.27.0).
- `size`는 파일의 바이트 크기이며, `"dir"`과 `"link"`는 `0`입니다.
- 디렉터리를 읽는 도중 삭제된 항목은 빠집니다.
- `path`가 존재하지 않거나, 디렉터리가 아니거나, 읽을 수 없으면 이유와 경로를 담은 메시지의 error
  Result를 반환합니다. 예: `No such file or directory: /data/in`.

`LIST_DIR_NAMES(path)`는 같은 항목들을 이름순으로, 각각 `{name, type}`으로 나열합니다 — 링크는
따라가지 않습니다(스펙 v0.28.0):

- `type`은 그 항목 자체의 종류입니다: 디렉터리는 `"dir"`, 심볼릭 링크는 `"link"`, 그 밖에는
  `"file"`. 링크는 파일을 가리키든 디렉터리를 가리키든 아무것도 가리키지 않든 모두 `"link"`입니다 —
  따라갈 수 없는 링크만 `"link"`로 표시하는 `LIST_DIR`과 다릅니다.
- 링크가 가리키는 대상은 전혀 확인하지 않으며, `size`도 없습니다. `LIST_DIR`가 다른 곳의 파일을
  가리키는 링크가 많은 디렉터리에서 느린 것은 링크를 하나하나 따라가기 때문이므로, 그런 곳에서
  `LIST_DIR_NAMES`가 훨씬 빠릅니다. 이름과 종류만으로 충분할 때 사용합니다.
- `LIST_DIR`과 마찬가지로 디렉터리를 읽는 도중 삭제된 항목은 빠지고, 나열할 수 없는 `path`는 error
  Result입니다 — 읽기 권한은 있지만 실행 권한이 없는 디렉터리처럼 항목을 확인할 수 없는 디렉터리도
  마찬가지입니다.

두 함수 모두 선택 인자 `pattern`을 받습니다: 각 항목의 이름에 맞춰 보는 glob으로, 맞는 항목만
남깁니다.

| 패턴 | 맞는 것 |
|---|---|
| `*` | 임의 길이의 문자열 (빈 문자열과 앞의 `.` 포함. 단, 점으로 시작하는 이름은 `"hidden": true`일 때만 나열됨) |
| `?` | 정확히 한 문자 |
| `[abc]`, `[a-z]` | 집합이나 범위 안의 한 문자 |
| `[!abc]` | 집합에 없는 한 문자 |
| `{csv,txt}` | 쉼표로 나눈 대안 중 하나 |
| `\` | 다음 문자를 글자 그대로: `"\\[x].csv"`는 이름 `[x].csv`에 맞음 |

```
csvs = UNWRAP(LIST_DIR_NAMES("/data/in", "*.csv"))
logs = UNWRAP(LIST_DIR("/data/logs", "app-2024-0?.{log,txt}"))
```

대소문자를 구분합니다. 단, Windows에서는 파일 시스템처럼 대소문자를 무시합니다. 패턴은 이름에만
맞춰 보며 나열하는 디렉터리는 언제나 `path`이므로, 빈 패턴이나 `/`가 들어간 패턴은 error Result이고
형식이 잘못된 패턴(닫히지 않은 `[`나 `{`)도 마찬가지입니다. 아무것도 맞지 않는 패턴은 빈 배열을
반환합니다.

`pattern`에는 패턴 여러 개를 `,`나 `;`로 구분해 넣을 수 있습니다(스펙 v0.42.0). 이름이 그중
하나에라도 맞는 항목이 남고, 언제나처럼 이름순으로 한 번만 나열됩니다:

```
images = UNWRAP(LIST_DIR("/data/in", "*.png, *.jpg; *.gif"))
```

- 구분자 바로 앞뒤의 공백은 어느 패턴에도 속하지 않으므로, `"*.png, *.jpg"`는 `"*.png,*.jpg"`로
  읽힙니다. 그 밖의 자리에 있는 공백은 이름의 한 문자입니다.
- `{...}` 안의 쉼표는 전처럼 대안을 나누고 `;`은 한 문자입니다. `[...]` 안에서는 둘 다 한
  문자입니다. `"*.{png,jpg}"`는 여전히 패턴 하나입니다.
- `,`나 `;`이 든 이름에 맞추려면 `\,`나 `\;`로 씁니다: `"a\\,b.csv"`는 이름 `a,b.csv`에 맞습니다.
- 그중 하나가 비어 있으면 — `"*.png,"`, `"a;;b"` — 빈 `pattern`처럼 error Result입니다. 형식이
  잘못된 패턴이 있으면 그 패턴을 알리는 error Result입니다.

##### 나열 옵션

두 함수 모두 그 항목들 가운데 무엇을 나열할지 정하는 객체 `options`를 받습니다(스펙 v0.46.0):

| 옵션 | 값 | 주지 않으면 |
|---|---|---|
| `type` | 나열할 종류: `"file"`, `"dir"`, `"link"` 중 하나, 또는 `"dir, file"`처럼 쉼표로 구분한 여러 개 | 모든 종류 |
| `hidden` | `true`면 숨김 항목도 나열 | `false`: 숨김 항목은 빠짐 |

```
photos  = UNWRAP(LIST_DIR(".", "*.png", {"type": "file"}))
folders = UNWRAP(LIST_DIR(".", {"type": "dir"}))
both    = UNWRAP(LIST_DIR(".", "*", {"type": "dir, file", "hidden": true}))
```

- `options`는 언제나 마지막 인자이므로 앞에 `pattern`이 없어도 됩니다. 빈 객체는 아무것도 요청하지
  않습니다: 옵션을 주지 않은 것과 같습니다.
- `type`은 나열 결과에 나오는 항목의 `type`입니다. `LIST_DIR`는 링크를 따라가므로 `"file"`이 파일을
  가리키는 링크도 남깁니다. `LIST_DIR_NAMES`에서는 모든 링크가 `"link"`이므로 `"file"`은 파일을
  가리키는 링크를 빼고, `"file, link"`는 남깁니다 — 디렉터리를 가리키는 링크도 함께 남습니다.
- 종류 앞뒤의 공백은 무시합니다.
- 이름이 점으로 시작하면 파일이든 디렉터리든 링크든, 어느 파일 시스템에서든 숨김 항목입니다.
  Windows의 숨김 속성은 보지 않습니다.
- 패턴이 숨김 항목을 되살리지는 않습니다: `LIST_DIR(".", ".env*")`는 빈 배열을 주고,
  `LIST_DIR(".", ".env*", {"hidden": true})`가 맞는 항목을 줍니다.
- 없는 종류나 없는 옵션은 error Result입니다. 예:
  `LIST_DIR() unsupported type 'folder' (use file, dir or link)`,
  `LIST_DIR() unsupported option 'hiden' (use type or hidden)`. 객체가 아닌 옵션, 문자열이 아닌
  `type`, 불리언이 아닌 `hidden`은 문자열이 아닌 `pattern`처럼 런타임 에러입니다.

### 타이밍

| 함수 | 설명 |
|---|---|
| `SLEEP(ms)` | 현재 스레드를 `ms` 밀리초 동안 일시 중지. 음수 `ms`는 런타임 에러 `SLEEP() duration cannot be negative` (스펙 v0.36.0). |
| `MILTIME()` | 현재 시간을 에포크 밀리초(정수)로 반환 |
| `DATE()` | 현재 날짜를 `"YYYY-MM-DD"` 문자열로 반환 |
| `TIME()` | 현재 시각을 `"HH:MM:SS"` 문자열로 반환 |

### 스레드

| 함수 | 설명 |
|---|---|
| `STOP_THREAD(keys, [reason])` | `multi` 블록의 스레드 — 키 하나나 키 배열 — 를 끝내며, 각각 그 함수의 `onstop` 블록을 거칩니다 (스펙 v0.39.0). `reason`은 멈춤의 메시지입니다 (스펙 v0.40.0). 워커나 monitor에서만; `{}`를 반환합니다. [스레드 멈추기](#스레드-멈추기)를 보세요. |
| `KILL_THREAD(keys, [reason])` | `multi` 블록의 스레드를 `onstop` 블록 없이 끝냅니다 (스펙 v0.39.0). |
| `PROGRESS(value)` | 호출한 스레드가 어디까지 했는지 알립니다 (스펙 v0.45.0): `value`는 어떤 값이든 되고, 그 스레드의 진행 상황으로 보관되어 블록의 monitor가 `result.key.value.progress`로 읽습니다. monitor 본문에서는 그 블록을 실행하는 스레드의 진행 상황입니다. `{}`를 반환합니다. [스레드 진행 상황](#스레드-진행-상황)을 보세요. |

### 셸

| 함수 | 설명 |
|---|---|
| `SHELL(cmd)` | 셸 명령을 실행합니다. 종료 코드 0이면 stdout과 함께 Result `ok`, 0이 아니면 출력과 함께 `error`를 반환합니다. |
| `SHELL(ctx, cmd)` | `SHELL_CTX()`에서 받은 컨텍스트를 사용하여 셸 명령을 실행합니다. Result를 직접 전달하세요 — `SHELL`이 자동으로 언래핑합니다. |
| `SHELL_CTX(cwd)` | 작업 디렉토리 `cwd`로 셸 컨텍스트를 생성합니다. 디렉토리가 존재하면 컨텍스트 객체와 함께 Result `ok`, 없으면 `error`를 반환합니다. |
| `SHELL_CTX(cwd, env)` | 작업 디렉토리와 환경 변수로 셸 컨텍스트를 생성합니다. `env`는 키-값 쌍 객체입니다. |

SHELL 출력 캡쳐는 호스트/런타임이 정한 상한을 가집니다. 상한을 넘으면 캡쳐된 출력의 오래된
바이트가 누락될 수 있고, 반환 Result에는 유지된 최신 suffix가 담깁니다. 완전한 대용량 출력이
필요한 스크립트는 명령 출력을 파일로 redirect하거나 호스트가 제공하는 스트리밍 기능을 사용해
명시적으로 읽어야 합니다. monitor의 `shell.output`은 진행 표시용 1라인 tail일 뿐이며 완전한
출력 계약이 아닙니다.

각 `SHELL()` 호출은 `/bin/sh -c <cmd>`를 통해 새 프로세스를 생성합니다. 영속 세션은 없습니다. `SHELL_CTX()`의 컨텍스트는 설정 객체일 뿐으로, 프로세스 상태를 유지하지 않습니다. `SHELL()`에 컨텍스트를 전달할 때는 `SHELL_CTX()`의 Result를 직접 전달하세요 — `SHELL`이 자동으로 Result를 언래핑하여 컨텍스트를 추출합니다.

### HTTP

| 함수 | 설명 |
|---|---|
| `HTTP_GET(url, [options])` | HTTP GET. Result 반환(아래 참고). |
| `HTTP_POST(url, body, [options])` | 문자열 `body`로 HTTP POST. Result 반환. |
| `HTTP(method, url, [options])` | 임의 메서드(PUT/DELETE/PATCH/...)용 범용 요청. `options.body`로 요청 본문 전달. |

`options`는 객체입니다: `{"headers": {"Key": "Value", ...}, "timeout": <ms>, "body": <HTTP()용>}` — 모두 선택. (`"headers"` 대신 `"header"` 도 허용.)

**요청 본문.** 문자열 body 는 그대로 전송되고, 그 외 값(객체/배열/숫자/불리언)은 **JSON 으로 직렬화**됩니다. 즉 `HTTP_POST(url, {"a": 1})` 는 `{"a":1}` 을 보냅니다(`a=1` 형태가 아님). 서버가 요구하면 `headers` 에 `"Content-Type": "application/json"` 을 넣으세요.

**Result 형태.** 요청이 완료되면 `value = {status, body, headers}`이고 `ok`는 2xx일 때만 true입니다(4xx/5xx도 `value`는 그대로 유지하되 `ok`는 false). 전송 단계 실패(잘못된 URL, DNS, 연결 거부, 타임아웃)는 `ok` false와 `value = {"status": 0, "body": "<에러 메시지>", "headers": {}}`를 반환합니다. 즉 `res.value`는 항상 이 객체이며 — `res.ok`와 `res.value.status`를 확인하세요.

```
res = HTTP_GET("http://service/health")
if res.ok == true then
    PRINT(res.value.body)
end
PRINT("status", res.value.status)
```

HTTP는 파일 I/O처럼 호스트가 제공하는 기능(`PlatformProvider`)입니다 — 제공자가 없는 환경에서는 미지원 에러를 반환합니다.

```
// 단일 명령
result = SHELL("echo hello")
PRINT(result.value)              // "hello"

// 컨텍스트 사용 (작업 디렉토리 + 환경 변수)
ctx = SHELL_CTX("/data/project", {"ENV": "prod"})
result = SHELL(ctx, "./build.sh")

// 에러 처리
result = SHELL("exit 1")
if result.ok == false then
    PRINT("명령 실패")
end
```

`SHELL()`은 비동기입니다 — multi 블록에서 셸 명령이 실행되는 동안 다른 스레드는 계속 실행됩니다. multi 블록 외부에서는 스크립트가 단순히 대기합니다.

> **런타임 가용성:** 셸 함수는 호스트가 제공하는 `TaskRunner`가 필요합니다. 파일 I/O와 ENV는 `PlatformProvider`가 필요합니다. JavaScript 런타임(브라우저/Node.js)에서는 이 함수들이 스텁으로 `{ok: false, value: "... is not available in this environment"}`를 반환합니다.

## 내장 프로퍼티

호스트 애플리케이션은 전역 변수로 접근 가능한 읽기 전용 프로퍼티를 주입할 수 있습니다:

```bash
# 커맨드 라인
java -jar propertee.jar -p '{"width": 100, "height": 200}' script.tee
```

```
// 스크립트 내부
area = width * height    // 20000
```

프로퍼티는 읽기 전용이며 변수 조회 체인의 최하위에 위치합니다 — 동일한 이름의 지역 또는 전역 변수가 우선합니다. 프로퍼티의 안쪽에 할당하면(`user.score = 110`) 그 프로퍼티의 전역 복사본에 쓰고, 스크립트는 그때부터 그 이름으로 복사본을 봅니다. 호스트의 값과 `_PROPS`는 그대로입니다.

### `_PROPS` — 모든 입력을 하나의 객체로

주입된 각 프로퍼티는 개별 변수로 접근할 수 있을 뿐 아니라, 입력 전체가 예약 객체 **`_PROPS`** 로도 노출됩니다. 덕분에 개별 키를 그대로 읽으면서 입력 전체를 한 번에 출력·순회·전달할 수 있습니다:

```
PRINT(a)                                 // 개별 키 (기존과 동일)
PRINT(_PROPS.a)                          // 객체를 통한 동일한 값
PRINT(JSON_FORMAT(_PROPS))               // {"a":40,"b":2}  — 전체 입력 덤프 (디버깅)
loop k in KEYS(_PROPS) do PRINT(k) end   // 입력 이름 순회
return { "echo": _PROPS }                // 호출자/시스템으로 전체 입력 전달
```

`_PROPS` 는 입력의 스냅샷입니다(자기 자신을 포함하지 않으므로 `JSON_FORMAT(_PROPS)` 가 안전합니다). 함수나 `multi` 설정 단계 내부에서는 다른 프로퍼티와 동일하게 `::_PROPS` 로 접근합니다. 입력에 실제로 `_PROPS` 라는 키가 있으면 그 값을 그대로 사용합니다.

### `_ARGS` — 위치 기반 호출 인자

예약 배열 **`_ARGS`** (스펙 v0.20.0)는 호출의 위치 인자를 담습니다 — CLI에서는 스크립트 경로
뒤의 모든 것입니다(옵션 파싱은 거기서 멈춥니다):

```
$ propertee2 deploy.tee prod eu-west 42
```

```
PRINT(LEN(_ARGS))                 // 3
PRINT(_ARGS.1)                    // "prod"      — 모든 배열처럼 1-based
target = _ARGS.2                  // "eu-west"
n = TO_NUMBER(_ARGS.3)            // 인자는 문자열 — 숫자 진입은 명시적으로
loop a in _ARGS do PRINT(a) end   // 전체 순회
```

- `_ARGS`는 **항상 존재**합니다: 인자가 없으면 빈 배열 `[]`입니다(부재가 아님 — `LEN(_ARGS)`는
  항상 안전). 원소는 전부 문자열이고 호출 순서 그대로입니다.
- 그 외에는 평범한 전역입니다: 함수·`multi` 설정 내부에서는 `::_ARGS`; 워커와 감시 쓰레드는 여느
  전역처럼 multi 진입 스냅샷으로 읽습니다.
- 인자는 **위치 기반이며 프로퍼티와 별개**입니다: `_PROPS`에 나타나지 않으므로 위의 순회·덤프
  패턴이 오염되지 않습니다. 이름 있는 설정은 `-p` 프로퍼티에, 호출자가 명령줄에 놓을 것은
  `_ARGS`에 담으세요.
- 입력 프로퍼티에 실제로 `_ARGS`라는 키가 있으면 그 값을 그대로 사용합니다 — `_PROPS`와 동일한
  우선순위 규칙입니다.
- 인자 공급 방식은 호스트 정의입니다: 레퍼런스 CLI는 스크립트 경로 뒤에서 받고(`-i` 포함, REPL
  세션과 공유), DAP 서버는 launch 설정의 `args`를, 임베딩 호스트는 `Engine.setArgs`를 씁니다.

## 외부 함수와 Result 패턴

호스트 애플리케이션은 커스텀 함수를 등록할 수 있습니다. 이들은 런타임 에러를 발생시키는 대신 에러 처리에 **Result 패턴**을 사용합니다:

```
// 외부 함수 호출
res = GET_BALANCE("alice")

if res.ok == true then
    PRINT("잔액:", res.value)
else
    PRINT("에러:", res.value)
end
```

Result 객체는 3개 필드를 가집니다:
- `ok` — 성공 시 `true`, 실패 시 또는 진행 중이면 `false`
- `value` — 성공 시 결과 값, 실패 시 에러 메시지 문자열, 진행 중이면 `{}`
- `status` — `"done"`, `"error"`, 또는 `"running"` (multi 블록의 진행 중인 스레드); 다른 스레드가 끝낸 스레드는 `"stopped"` (스펙 v0.39.0)

외부 함수 결과에는 `ok`로 충분합니다 — `res.ok == true`를 확인하세요. `status` 필드는 주로 multi 블록 스레드 결과를 위해 존재하며, `"running"` (아직 완료되지 않음)과 `"error"` (실패로 완료됨)를 구분합니다 — 둘 다 `ok: false`입니다.

외부 호출의 Result는 런타임이 만듭니다: 호스트 함수가 무엇을 반환하든 ok Result의 `value`가 되며 — 호스트가 만든 Result도 그 안에 들어감 — 던진 것은 그 메시지를 담은 에러 Result가 됩니다. 호스트 함수는 `Result.ok(value)`가 아니라 값 자체를 반환합니다 (스펙 v0.37.0부터 명시; 레퍼런스 런타임은 늘 이렇게 했고, JavaScript 런타임도 이제 같음).

### Genuine Result와 `FAIL`, `UNWRAP`

스펙 v0.10.0에서 추가.

**Genuine Result.** 런타임이 생성한 Result 객체 — Result를 반환하는 빌트인(`JSON_PARSE`, `GET`, `SHELL`/`SHELL_CTX`, `HTTP`/`HTTP_GET`/`HTTP_POST`, 파일 I/O 그룹 — 단 일반 boolean을 반환하는 `FILE_EXISTS`와 일반 배열을 반환하는 `FILE_LINES`는 제외), 외부 함수 호출(동기·비동기, 타임아웃 에러 포함), `multi` 스레드 수집 항목 — 과 `OK`/`ERR` 생성자가 만든 Result는 *genuine Result*입니다: 런타임이 그 출처를 기억합니다. 같은 세 필드를 가진 스크립트 객체 리터럴은 일반 객체이지 genuine Result가 **아닙니다**.

이 구별은 `TYPE_OF`(여전히 `"object"`), 표시, 동등성, JSON 직렬화에는 보이지 않습니다; 오직 `IS_RESULT`, `UNWRAP`, `otherwise`만 관찰합니다 (스펙 v0.37.0). genuine Result의 복사본(할당, 인자 전달, `PUSH`, 깊은 복사)은 genuine Result이며, 필드를 변경해도 출처는 사라지지 않습니다. 출처는 JSON을 통과하지 못합니다: `JSON_FORMAT`은 genuine Result를 일반 3필드 객체로 렌더링하고, `JSON_PARSE`된 데이터 내부에는 genuine Result가 없습니다 (`JSON_PARSE` 자체가 반환하는 래퍼 Result는 genuine입니다).

**승격(escalation).** Result 패턴은 복구 가능한 에러를 명시적 값으로 만듭니다; `FAIL`은 스크립트가 치명적이라고 판단한 에러를 위한 명시적 승격입니다 — 호출 지점에서 일반 런타임 에러를 발생시켜, 다른 런타임 에러와 정확히 동일하게 런이 실패합니다:

```
res = HTTP_GET(url)
if not res.ok then
    FAIL("upstream failed: " + res.value.body)
end
```

`UNWRAP`은 검사-후-승격 체인을 호출 하나로 압축합니다 — 별도의 에러 메커니즘이 아니라 `FAIL`로 탈설탕됩니다:

```
// UNWRAP(res) ≡  if not res.ok then FAIL(TO_STRING(res.value)) end  ... 그리고 res.value
user = UNWRAP(fetch(1))
data = UNWRAP(JSON_PARSE(text), "config parse")   // 에러 메시지: "config parse: <파싱 에러>"
```

`multi` 스레드 안에서 `FAIL`(과 승격되는 `UNWRAP`)은 해당 스레드만 실패시킵니다 — 실패는 `{status: "error", ok: false, value: <메시지>}`로 수집되고 런은 계속됩니다 (여느 워커 런타임 에러와 동일).

호스트에 **구조화된** 에러(메시지 문자열이 아니라)를 전달해야 하는 스크립트는 승격 대신 Result를 데이터로 반환하세요 — `FAIL`/`UNWRAP`은 실패를 메시지 문자열로 납작하게 만듭니다.

### 비동기 외부 함수

호스트 애플리케이션은 다른 ProperTee 스레드를 멈추지 않는 블로킹 I/O(데이터베이스 쿼리, HTTP 요청, 파일 읽기)를 위해 **비동기 외부 함수**를 등록할 수 있습니다. `registerExternal()` 대신 `registerExternalAsync()`를 사용합니다:

```java
// Java 호스트 — 5초 타임아웃 비동기 함수
interpreter.builtins.registerExternalAsync("DB_QUERY", new BuiltinFunction() {
    public Object call(List<Object> args) {
        String sql = (String) args.get(0);
        // 백그라운드 스레드에서 실행 — 블로킹 가능; Result는 런타임이 만듦
        return database.execute(sql);
    }
}, 5000);
```

```javascript
// JavaScript 호스트 — 비동기 함수 (타임아웃 없음)
visitor.registerExternalAsync("HTTP_GET", (url) => {
    const response = await fetch(url);
    return response.json();
});
```

스크립트 측에서는 비동기 함수와 동기 외부 함수가 동일하게 보입니다:

```
// 스크립트는 GET_BALANCE가 동기인지 비동기인지 알 필요 없음
res = GET_BALANCE("alice")
if res.ok == true then
    PRINT("잔액:", res.value)
end
```

**동작 방식:**
- 호출 스레드는 비동기 작업이 완료(또는 타임아웃)될 때까지 **블로킹**됩니다
- `multi` 블록 내의 다른 스레드는 **계속 실행**됩니다 — 호출 스레드만 일시 정지
- `multi` 블록 외부에서는 스크립트가 단순히 대기합니다 (실행할 다른 스레드 없음)
- 결과는 동일한 Result 패턴 사용: 성공 시 `{ok: true, value: ...}`, 실패 시 `{ok: false, value: "에러 메시지"}`
- 함수가 반환한 것은 ok Result의 값이 되고, 던진 예외는 그 메시지를 담은 에러 Result가 됩니다

**타임아웃:** 선택적 타임아웃 매개변수(밀리초)는 스레드 대기 시간을 제한합니다. 작업이 타임아웃을 초과하면 함수는 `{status: "error", ok: false, value: "timeout"}`을 반환합니다:

```
// 호스트가 100ms 타임아웃으로 등록
// registerExternalAsync("FAST_LOOKUP", func, 100)

res = FAST_LOOKUP("key")
if res.ok == true then
    PRINT(res.value)
else
    PRINT("타임아웃 또는 에러:", res.value)   // "timeout"
end
```

**제한 사항:**
- 비동기 함수는 `monitor` 블록 내에서 호출할 수 없습니다 (런타임 에러)
- 같은 문장에서 여러 비동기 호출은 지원되지 않습니다 — 별도 문장을 사용하세요
- 비동기 함수는 딥카피된 인수를 받습니다 (스레드 안전)

### 호스트 환경 제한

호스트 애플리케이션은 사용 가능한 언어 키워드와 내장 함수를 제한할 수 있습니다:

```
// Java 호스트
Set<String> hidden = new HashSet<String>();
hidden.add("multi");
hidden.add("loop");
interpreter.setHiddenKeywords(hidden);

Set<String> ignored = new HashSet<String>();
ignored.add("SHELL");
interpreter.setIgnoredFunctions(ignored);

// JavaScript 호스트
visitor.setHiddenKeywords(["multi", "loop"]);
visitor.setIgnoredFunctions(["SHELL"]);
```

**숨김 키워드**는 그 문을 사용하는 스크립트를 실행 자체가 거부되게 합니다:

```
// "if"가 숨겨진 경우:
x = 10
if x == 10 then    // 'if' is not available in this environment — 스크립트 전체 거부
    PRINT(x)
end
```

숨길 수 있는 키워드: `if`, `loop`, `function`, `multi`, `thread`, `debug`. `if`를 숨기면 `if`/`elseif`/`else` 문 전체가 막힙니다. `onerror`, `onstop`, `otherwise`는 숨길 수 없습니다: 핸들러나 fallback이 실행하는 것도 호스트의 제한 아래에 있습니다.

**무시된 함수**는 그 함수를 호출하는 스크립트를 실행 자체가 거부되게 합니다:

```
// "SHELL"이 무시된 경우:
x = SHELL("echo hello")   // 'SHELL' is not available in this environment — 스크립트 전체 거부
```

내장 함수와 외부 함수 모두 무시할 수 있습니다. 일반 함수 호출과 multi 블록 `thread` 생성의 함수 호출 모두에서 검사됩니다. 이름마다 따로 막습니다: `PRINT`를 무시해도 `PRINTF`는 쓸 수 있으므로, 스크립트 출력을 막으려는 호스트는 둘 다 무시해야 합니다.

**로드 시점 거부 (스펙 v0.14.0).** 차단된 구문 — 숨김 키워드나 무시된 함수 호출 — 을 소스 **어디에서든**(죽은 분기 포함) 이름으로 언급하는 스크립트는 아예 실행되지 않습니다. 런은 **첫 문장이 실행되기 전에** 거부되며, 문서 순서상 **첫 번째 위반**으로 `Runtime Error at line L:C: 'X' is not available in this environment` 형태로 실패합니다. 위반 구문 앞의 어떤 것도 실행되지 않습니다 — 출력도, 부수 효과도 없습니다 — 그래서 위 예시의 `x = 10`은 결코 실행되지 않습니다. 검사가 트리 전체를 스캔하므로 실행되지 않는 분기의 차단 구문(`if false then SHELL(...) end`)도 스크립트를 거부시키고, `thread` spawn을 통해서만 도달하는 차단 함수(`thread a: blocked_fn()`)도 워커 안이 아니라 로드 시점에 거부됩니다(스펙 v0.13.0의 워커-격리 동작을 대체 — 워커에 도달하지 않습니다). 언어에 간접 호출이 없고(호출 지점은 리터럴 이름) 키워드는 정적이므로 이 스캔은 정확합니다. 스펙 v0.37.0의 로드 시점 검사 — 잘못 놓인 `onerror`(또는 `onstop`), 다음 줄에서 시작하는 `return` 값, 루프 밖의 `break`나 `continue` — 도 같은 방식으로 스크립트를 거부하며, 두 종류를 통틀어 문서 순서상 첫 위반이 보고됩니다.

같은 스캔은 *모든* 위반을 한 번에 반환하는 **호스트 API**로도 노출됩니다 — 레퍼런스 런타임의 `Engine.validate(source)`, propertee-java의 `interpreter.validate(tree)`, propertee-js의 `visitor.validate(tree)` — 숨김 키워드 구문과 무시된 함수 호출마다 `line L:C: 'X' is not available in this environment` 항목을 하나씩 내며, 스크립트를 실행하지 않고 점검하려는(예: 에디터에서 모든 문제를 보고) 호스트를 위한 것입니다.

## 실패 다루기

스펙 v0.37.0에서 추가. 실패는 두 가지 방식으로 스크립트에 닿고, 각각 자기 도구가 있습니다.
아무도 대비하지 않은 실패는 실행을 멈추고, `onerror`는 실행이 끝나기 직전에 기록하고 알리고
보고할 한 곳을 줍니다. 스크립트가 예상한 실패는 그 줄에서 다루고, `otherwise`가 대신 쓸 값이나
할 일을 말합니다. `UNWRAP`은 그 곁에 그대로 남습니다:

| 도구 | 용도 | 쓰는 자리 |
|---|---|---|
| `UNWRAP` | 반드시 있어야 하는 값: 그 값, 아니면 실행이 멈춤 | 식 안 어디서나 |
| `otherwise` | 스크립트가 예상한 실패: 대신 쓸 값이나 할 일 | 문장 끝 |
| `onerror` | 실행이 멈출 때 할 일 | import 바로 뒤에 한 번 |

```
onerror failure do
    PRINT("Job failed:", failure.message, "at line", failure.line)
    APPEND_FILE("/logs/job.log", DATE() + " " + failure.message + "\n")
    return {"failed": true, "reason": failure.message}
end

input = _ARGS.1
loop line in FILE_LINES(input) infinite do      // 읽을 수 없는 파일은 실행을 멈춤
    record = JSON_PARSE(line) otherwise err do  // JSON이 아닌 줄은 건너뜀
        PRINT("skipped:", err.message)
        continue
    end
    PRINT(record.id)
end
```

둘 다 try/catch가 아닙니다. 런타임 에러 뒤에 다시 이어지는 것은 없고, `otherwise`는 Result만
봅니다 — 왼쪽을 계산하다 난 에러는 전처럼 실행을 멈춥니다.

### `otherwise`

```
lines = READ_LINES(f) otherwise []                  // 대신 쓸 값
lines = READ_LINES(f) otherwise continue            // 다음 항목으로; break, return도 가능
lines = READ_LINES(f) otherwise err do              // 블록; err가 실패를 설명
    PRINT("skipped", f, err.message)
    continue
end
WRITE_FILE(path, text) otherwise PRINT("not saved") // 문장: 값을 계산한 뒤 버림
```

값 형태는 스프레드시트의 `IFERROR`가 하는 일을 합니다. `or`는 여전히 boolean 전용입니다.

**문법.**

- `otherwise`는 문장을 끝냅니다: 할당, 값이 있는 `return`, 식 문장. 식 안에는 절대 오지 않습니다:
  `PRINT(f() otherwise 0)`은 문법 에러입니다.
- fallback은 값, `continue`, `break`, 값이 있거나 없는 `return`, 또는 블록 `do ... end`이며, 블록은
  실패에 이름을 붙일 수 있습니다: `otherwise err do ... end`.
- `thread` 문에는 붙지 않습니다: 워커의 실패는 그 항목이 됩니다.

```
statement       : assignment otherwiseClause?                # AssignStmt
                | ...
                | expression otherwiseClause?                # ExprStmt
                ;
flowControl     : ...
                | K_RETURN (expression otherwiseClause?)?    # ReturnStmt
                ;
otherwiseClause : K_OTHERWISE fallback ;
fallback        : K_CONTINUE                                 # FallbackContinue
                | K_BREAK                                    # FallbackBreak
                | K_RETURN (expression otherwiseClause?)?    # FallbackReturn
                | name=ID? K_DO block K_END                  # FallbackBlock
                | expression otherwiseClause?                # FallbackValue
                ;
```

**규칙.**

1. **보는 것**은 왼쪽 값입니다:
   - `ok`가 true인 genuine Result는 그 `value`를 줍니다;
   - `ok`가 false인 genuine Result는, `"running"`도 포함해, fallback을 줍니다;
   - 그 밖의 값은 아무것도 실패하지 않았어도 런타임 에러입니다:
     `'otherwise' needs a Result, but TO_NUMBER() gave a number`. Result를 돌려주지 않는 함수는
     첫 실패가 아니라 첫 실행에서 드러납니다.

   genuine은 v0.10.0의 표식입니다([Genuine Result](#genuine-result와-fail-unwrap)): `ok`와 `value`
   필드가 있는 일반 객체는 Result가 아닙니다.
2. **try가 아님.** 왼쪽을 계산하는 동안 난 에러 — 인자, 멤버 접근, 호출한 함수의 본문 — 는 평소처럼
   실행을 멈춥니다. `READ_JSON_FILE(f).enabled otherwise false`는
   `Property 'enabled' does not exist`로 멈춥니다. 없을 수도 있는 멤버는 Result를 돌려주는
   `GET`으로 읽습니다(스펙 v0.38.0): `enabled = GET(config, "enabled") otherwise false`.
3. **fallback은 실패했을 때만 실행됩니다.** `otherwise defaultLines()`는 읽기가 실패했을 때만
   `defaultLines`를 부릅니다. 정상적으로 돌아온 값 — `false`, `0`, `""`, `[]`, `null` — 은 실패가
   아닙니다.
4. **fallback인 Result는 `UNWRAP`처럼 풀립니다**: 그 값, 아니면 그 메시지로 실행이 멈춥니다.
   `x = READ_FILE(a) otherwise READ_FILE(b)`는 "a, 안 되면 b, 그것도 안 되면 멈춤"으로 읽힙니다.
   fallback은 이어 쓸 수 있습니다: `READ_FILE(a) otherwise READ_FILE(b) otherwise ""`. `UNWRAP`처럼
   `otherwise` 양쪽 모두 한 겹만 벗깁니다: 값 안의 Result는 Result로 남으므로
   `x = ERR("a") otherwise OK(OK(1))`은 `x`를 `OK(1)`로 둡니다.
5. **블록**은 문장에 따라 정해진 방식으로 끝나야 합니다:

   | 블록이 따르는 것 | 해야 할 일 |
   |---|---|
   | 변수에 대한 할당 — `lines = ...` | 떠나기 — `continue`, `break`, `return`, `FAIL` — 또는 `lines` 설정 |
   | 멤버나 요소에 대한 할당 — `config.port = ...`, `rows.$i = ...` | 떠나기 |
   | `return` (fallback `return` 포함) | 떠나기 |
   | 식 문장 | 없음; 그냥 끝나도 됨 |

   그렇게 하지 않고 `end`에 닿으면 `end` 위치에서 런타임 에러입니다:
   `The 'otherwise' block must set 'lines' or leave with continue, break, return or FAIL`, 또는
   `The 'otherwise' block must leave with continue, break, return or FAIL`. 값을 설정할 수 있는
   것은 실패가 값을 정하는 경우가 있기 때문이고, 변수에만 허용하는 것은 블록이 실행되는 동안 멤버의
   자리가 바뀔 수 있기 때문입니다: `rows.$i = f() otherwise err do i = i + 1; rows.$i = 0 end`에서
   블록은 다른 요소를 설정합니다. 블록은 변수에 대한 할당을 직접 실행해서 설정합니다 — 블록이 부른
   함수 안의 할당은 해당하지 않습니다. top level에서 `lines`와 `::lines`는 같은 변수입니다. 블록
   안의 `multi` setup은 자기 지역 변수를 가진 블록 자신의 코드이므로, top level에서는 `::lines`로
   설정합니다. 블록이 설정하면 할당은 더 할 일이 없습니다. 값 fallback은 어떤 대상과도 쓸 수 있습니다
   (`rows.$i = f() otherwise 0`): fallback을 포함한 우변이 대상 자리보다 먼저 계산되며, 모든 할당이
   그렇습니다([값 의미론](#값-의미론)).
6. 블록이 이름 붙인 **실패**는 객체입니다:

   | 필드 | 값 |
   |---|---|
   | `message` | 항상 문자열 — `UNWRAP`이 보고할 텍스트 (`TO_STRING(value)`) |
   | `value` | 실패한 Result의 값 그대로 — HTTP라면 `{status, body, headers}` |

   필드는 나중에 추가될 수 있지만 제거되지 않습니다. 이름은 루프 변수 규칙을 따릅니다: top level에서는
   전역, 함수 안에서는 지역이며, 같은 이름의 변수를 대체합니다.
7. **흐름.** fallback `continue`, `break`, `return`은 그 자리에서 그 문장이 하는 일을 합니다.
   `continue`와 `break`는 같은 함수 본문에서 자신을 둘러싼 가장 안쪽 루프에 작용합니다
   ([Break와 Continue](#break와-continue)). `return`은 함수에서 돌아가고, monitor iteration을
   끝내며, top level에서는 실행을 성공으로 끝냅니다 — 핸들러 없이. `multi` 설정 단계에서도 같은
   규칙이 적용됩니다. 그중 하나가 설정 단계 자체를 벗어나면 — `return`, 또는 루프가 블록 바깥에 있는
   `break`나 `continue` — 그때까지 모은 스레드는 시작하지 않습니다. 설정 단계 안 루프의 `break`나
   `continue`는 설정 단계를 계속 진행시킵니다.
8. **어디서나.** `otherwise`는 함수, `multi` 워커, monitor 본문, 핸들러에서 동작합니다. 워커의
   항목은 Result이므로 `n = r.count otherwise 0`은 워커의 값이나 0을 읽습니다. monitor에서는 캡쳐된
   항목을 `UNWRAP`처럼 읽습니다: 끝난 항목은 thread information 객체(v0.21.0)를, `"running"`
   항목은 fallback을 줍니다.

`otherwise`는 스크립트 코드를 되감지 않습니다. 호출자가 복구하기를 바라는 스크립트 함수는
`ERR(...)`을 반환합니다; 그 안의 에러는 실행을 멈춥니다. 함수 전체의 모든 에러를 잡는 일은 여전히
`multi` 워커의 몫입니다. 스레드 순수성은 실패한 워커가 반쯤 쓴 전역을 남기지 않게 하지만, 워커가 한
파일 쓰기, 요청, 명령을 되돌리지는 않습니다.

`otherwise` 뒤의 `return`은 같은 줄에서 값을 가져옵니다: `otherwise return` 다음 줄에 문장이 오면
로드 시점에 거부됩니다([반환 값](#반환-값)) — `otherwise return {}`로 쓰거나 블록을 거기서 끝내세요.

### `onerror`

```
onerror failure do
    PRINT("Job failed:", failure.message)
    return {"failed": true}
end
```

**문법과 위치.**

- `onerror 이름 do ... end`. `onerror`는 한 단어의 예약어입니다(스펙 v0.40.0; v0.37.0부터는
  `on error`). 이름은 에러를 받으며, 핸들러가 쓰지 않으면 생략할 수 있습니다 — `onerror do ... end`.
  `on`과 `error`는 평범한 이름입니다.
- 핸들러는 최대 하나이며, top level에서 import 바로 뒤에 둡니다. 문법은 이를 문장으로 받아들이고,
  다른 곳에 있으면 로드 시점 검사가 거부하므로 사용자는 파서 메시지가 아닌 분명한 메시지를 봅니다:
  - `'onerror' must come right after the imports`
  - `A script can have only one 'onerror'`
- import mode에서 핸들러는 모든 top-level 코드처럼 건너뜁니다. 직접 실행한 모듈은 자기 핸들러를
  씁니다.

**실행되는 때.**

| 상황 | 핸들러 |
|---|---|
| 스크립트 실행 중 런타임 에러 — 내장 함수, 연산자, 정의되지 않은 이름, 루프 한도, `FAIL`, `UNWRAP` | 실행 |
| `otherwise` 블록 안의 에러 | 실행 |
| `otherwise`가 받은 실패 | 실행 안 함 — 에러가 되지 않았음 |
| import한 함수 안의 에러 | 실행; 에러의 `source`가 모듈을 가리킴 |
| `multi` 설정 단계나 블록 뒤의 에러 | 실행 |
| 워커의 에러, monitor iteration의 에러 | 실행 안 함 — 전처럼 수집·보고됨 |
| `STOP_THREAD`나 `KILL_THREAD`가 끝낸 워커 (스펙 v0.39.0) | 실행 안 함 — 그 항목이 `"stopped"` |
| 정상 종료, top-level `return` 포함 (top level의 `otherwise return`도) | 실행 안 함 |
| 시작 전에 거부된 스크립트 — 문법 에러, 차단 구문, import 해석, 로드 시점 검사 | 실행 안 함 |
| 에러 전에 요청된 중지 — 호스트의 시간 제한, 사용자의 Stop, 디버거의 Quit — 중지가 일으킨 실패 포함 (종료된 `SHELL` 명령 등) | 실행 안 함 — 실행은 실패가 아니라 중지됨 |
| 핸들러 실행 중 요청된 중지 | 핸들러를 끝냄; 실행은 실패로 남음 |
| 자원 고갈 (메모리, 스택) | 보장되지 않음 |

핸들러는 실행마다 최대 한 번 실행됩니다.

**에러.** `onerror` 뒤의 이름은 객체를 받습니다:

| 필드 | 값 |
|---|---|
| `message` | `Runtime Error at line L:C:` 앞부분을 뺀 에러 메시지 |
| `line`, `column` | 에러가 난 곳, 에러 보고와 같게 — 둘 다 1부터 셈; 내장 함수의 에러는 호출 위치 |
| `source` | source id — entry 스크립트나 모듈의 것 |

- 핸들러는 top-level 코드이므로 이름은 전역이며, 핸들러 실행 직전에 설정되어 같은 이름의 전역을
  대체합니다 — 반복 변수 규칙. 전역이므로 조회 순서상 같은 이름의 호스트 프로퍼티보다 앞서고, 호출자가
  에러를 가릴 수 없습니다.
- 핸들러가 부른 함수에서는 `::failure`로 닿습니다; 넘겨주는 편이 더 읽기 좋습니다: `notify(failure)`.
- 런타임은 다른 이름을 설정하지 않습니다: 스펙 v0.40.0 전까지 에러를 담던 `_ERROR`는 평범한 이름입니다.
- 필드는 이후 버전에서 추가될 수 있지만 제거되거나 이름이 바뀌지 않습니다.

**규칙.**

1. **순서.** 런타임은 원래 에러를 보고하고, 핸들러를 실행하고, 실행을 실패로 끝냅니다. 에러는
   핸들러가 시작하기 전에 보고되므로, 멈추거나 실패하는 핸들러도 에러를 가릴 수 없습니다.
2. **스코프.** 핸들러는 top-level 코드입니다: 전역을 그냥 이름으로 읽고 씁니다. 에러가 난 순간의
   상태를 봅니다 — 실패한 함수의 지역 변수는 사라졌고, 아직 할당되지 않은 전역은 존재하지 않으므로,
   핸들러가 보고할 전역은 핸들러 바로 뒤에서 할당해 두세요(`done = 0`). 함수는 그 정의가 실행된 뒤에
   존재합니다([함수](#함수)). 핸들러가 시작하기 전에 런타임은 스크립트가 아직 닿지 않은 root 바로 아래의
   정의들을, import mode가 등록하듯 순서대로 실행합니다. 그래서 핸들러는 실패한 줄 아래에 정의된
   함수를 부를 수 있고, 같은 이름의 뒤쪽 정의는 실행이 거기까지 갔을 때처럼 앞쪽 정의를 대체합니다.
   실패하는 정의 — 대문자 이름 (v0.12.0) — 는 핸들러 안의 에러입니다 (규칙 5).
3. **호스트에 줄 값.** 핸들러 안의 `return value`는 그 값을 실패와 함께 호스트에 넘깁니다;
   `return`이 없으면 `{}`입니다. 실행은 여전히 실패합니다.
4. **재개 없음.** 핸들러 안의 어떤 것도 스크립트를 이어 가거나 실패를 성공으로 바꿀 수 없습니다.
5. **핸들러 안의 에러**는 핸들러를 멈추고 `[HANDLER ERROR] ...`로 보고됩니다; 핸들러에 다시
   들어가지 않습니다. 실행은 원래 에러로 실패하고, 호스트는 반환 값으로 `{}`를 받습니다.
6. **한도와 중지.** 핸들러는 실행의 한도 — 루프 한도와 호스트의 시간 제한 — 아래에서 실행됩니다.
   실행 중 요청된 중지 — 시간 제한, 사용자의 Stop, 디버거의 Quit — 는 핸들러를 끝내고, 실행은 원래
   에러로 실패한 채 남습니다.
7. **디버깅.** 핸들러 안의 `debug` 문과 중단점은 다른 메인 스레드 코드에서처럼 동작합니다.
8. **`otherwise`는 핸들러에서도** 어디서나처럼 동작하므로, 한 단계를 best-effort로 할 수 있습니다:
   `APPEND_FILE(log, line) otherwise err do PRINT("log not written:", err.message) end`.
9. **혼자.** 핸들러가 시작할 때 워커나 monitor는 실행 중이지 않습니다. 메인 스레드는 `multi`
   블록에서 모든 스레드가 끝날 때까지 기다리고([Multi 블록, 의미론](#의미론)), 워커와 monitor의
   에러는 핸들러에 닿지 않으며, `multi` 블록은 첫 워커가 시작하기 전에 `limit`처럼 monitor 간격을
   검사합니다.

**호스트가 받는 것.**

- 실행은 세 가지 중 하나로 끝납니다. 반환한 값과 함께 **완료**되거나, 원래 에러 — 핸들러의 이름이 받는 것처럼
  `message`, `line`, `column`, `source` — 와 핸들러가 어떻게 끝났는지(반환한 값, `return`이 없으면
  `{}`, 핸들러의 에러, 또는 핸들러를 끝낸 중지)와 함께 **실패**하거나, 호스트가 **중지**합니다.
- **실패냐 중지냐는 에러가 나는 순간 한 번 정해집니다.** 아직 중지 요청이 없으면 실행은 실패한
  것입니다; 나중에 요청된 중지는 핸들러와 실행 중인 것을 끝내지만 실행은 원래 에러로 실패한 채
  남습니다. 이미 중지가 요청되어 있으면 에러가 무엇이든 실행은 중지되고 핸들러는 실행되지 않습니다 —
  중지 자체가 호출을 실패시킬 수 있기 때문입니다 (`SHELL` 명령을 종료함).
- 반환된 값을 호스트가 어떻게 보여 주는지는 호스트가 정합니다; 실행이 어떻게 끝났는지는 그렇지
  않습니다.

### 곁에 남는 `UNWRAP`

`otherwise`는 `UNWRAP`을 대신하지 않습니다:

- **식 안.** `otherwise`는 거기 오지 못하지만 `UNWRAP`은 옵니다:
  `loop entry in UNWRAP(LIST_DIR_NAMES(dir)) do`, `PRINT(UNWRAP(result.job).key)`. 없으면 값을 따로
  한 줄과 블록으로 받아야 합니다:
  `entries = LIST_DIR_NAMES(dir) otherwise err do FAIL(err.message) end`.
- 내장 함수가 Result로 보고하는 실패는 그 자체로 실행을 멈추지 않습니다. `UNWRAP`은 그것을 멈추게
  하는, 그래서 핸들러에 닿게 하는 짧은 방법입니다.
- **두 번째 인자 `message`**는 에러와 핸들러가 받는 `message`에 단계 이름을 남깁니다:
  `UNWRAP(JSON_PARSE(text), "config parse")`는 `config parse: <parse error>`를 보고합니다.
- `otherwise`는 Result를 `UNWRAP`처럼 읽습니다: fallback Result, `err.message`, monitor 항목 모두
  `UNWRAP`의 읽기를 따릅니다.

`UNWRAP`은 내장 함수로 남습니다: 인터프리터가 직접 처리하므로 스크립트가 정의할 수 없고 호스트가
대체할 수 없습니다([이름 해석](#이름-해석)). 의미론은
[Genuine Result와 `FAIL`, `UNWRAP`](#genuine-result와-fail-unwrap)에 있습니다.

## 주석

```
// 한 줄 주석

/* 여러 줄
   주석 */
```

## 세미콜론

세미콜론은 선택 사항이며 줄바꿈처럼 공백으로 처리됩니다. 아래 두 코드는 동일합니다:

```
x = 1; y = 2; z = 3
```

```
x = 1
y = 2
z = 3
```

줄바꿈이 의미를 갖는 유일한 곳: `return`의 값은 `return` 줄에서 시작합니다 (스펙 v0.37.0) — [반환 값](#반환-값)을 보세요.

## 출력 형식

값이 출력되거나 표시될 때:

| 타입 | 형식 | 예시 |
|---|---|---|
| 정수 | 소수점 없음 | `42` |
| 소수 (정수 결과) | 소수점 없음 | `5` (`5.0`이 아님) |
| 소수 (소수 결과) | 소수점 포함 | `3.14` |
| 문자열 | 따옴표 없음 | `hello` |
| 불리언 | 소문자 | `true` |
| 빈 객체 | 중괄호 | `{}` |
| `null` | 따옴표 없는 단어 | `null` |
| 배열 | 대괄호 | `[ 1, 2, 'hello' ]` |
| 객체 | 중괄호 | `{ "name": 'Alice', "age": 30 }` |

배열 및 객체 내부의 문자열은 작은따옴표로 표시됩니다. `PRINT`로 출력되는 최상위 문자열은 따옴표가 없습니다.

`null`은 빈 객체이고, 두 가지로 쓰이는 유일한 값입니다: `null`로 들어온 것은 `null`, 그 밖에는
`{}`입니다([`null`은 빈 객체입니다](#null은-빈-객체입니다)).

### 숫자 표시 (스펙 v0.14.0)

숫자는 **ECMA-262 `Number::toString`**으로 렌더링됩니다 — `PRINT`, `TO_STRING`, `JSON_FORMAT`,
배열/객체 내부 렌더링 전부 동일합니다. 실무적으로:

- 같은 값으로 되돌아오는(round-trip) **최단 십진 자릿수** — `10 / 3` → `3.3333333333333335`,
  `0.1 + 0.2` → `0.30000000000000004`. 정합 값은 소수부를 표시하지 않으므로(`5.0`이 아닌 `5`)
  위 표의 규칙이 성립합니다.
- 크기가 `[1e-6, 1e21)` 범위이면 **평문**(비지수) 형식: `0.0001`, `15000000.5`, `6000000000`,
  `123456789012345680000`. 일상 대역 — 타임스탬프, 작은 비율, id — 이 읽기 쉬운 채로 유지되고,
  출력은 유효한 JSON입니다.
- 그 범위 밖은 **지수** 형식으로, 불필요한 가수 소수점 없이 `e+`/`e-`로 표기: `1e+21`, `1e-7`,
  `1e+300`.

> 유효 자릿수는 그 값의 *최단 round-trip* 십진수입니다. 서브노멀 극단(`5e-324` 부근)의 일부 값은
> 호스트 플랫폼의 최단-자릿수 루틴이 한 자리 다를 수 있는 지점으로, 구현 정의이며 컨포먼스
> 스위트 밖입니다. 일반적인 프로그램이 만드는 값은 영향받지 않습니다.

값을 소수 몇 자리로 반올림하려면 `ROUND(x, 2)`와 그 짝 함수를([자릿수 반올림](#자릿수-반올림)),
끝자리 0까지 정해진 자릿수로 보여 주려면 `TEXT(x, "0.00")`을([숫자 모양](#숫자-모양)) 쓰세요.

## 런타임 에러

ProperTee는 모든 런타임 에러를 난 곳과 함께 보고합니다 — 줄과 열, 둘 다 1부터 셉니다 (스펙 v0.37.0; 전에는 열을 0부터 출력했음). 내장 함수의 에러는 호출 위치를 가집니다 (스펙 v0.37.0 전에는 위치가 없었음):

```
Runtime Error at line 5:3: Variable 'x' is not defined
```

[`onerror` 핸들러](#onerror) 안의 에러는 워커의 에러가 `[THREAD ERROR] ...`로 보고되듯 `[HANDLER ERROR] ...`로 보고됩니다.

주요 에러 조건:

| 조건 | 에러 |
|---|---|
| 미정의 변수 | Variable 'x' is not defined |
| 미정의 함수 | Unknown function 'foo' |
| 산술 타입 불일치 | Arithmetic operator '+' requires numeric operands |
| 변환 불가능한 `+` 피연산자 | Addition requires numeric or string operands |
| `and`/`or`에 비불리언 | Logical AND requires boolean operands |
| `if`/`loop` 조건에 비불리언 | Condition requires a boolean value |
| 비컬렉션에 `LEN` | LEN() requires a string, array, or object argument |
| 단일 인자 `RANDOM` | RANDOM() requires zero or two arguments |
| 정수 범위 안의 정수가 아닌 `RANDOM` 경계 | RANDOM() bounds must be integers within ±9,007,199,254,740,991 |
| `min`이 `max`보다 큰 `RANDOM` | RANDOM() min cannot be greater than max |
| 0으로 나누기 | Division by zero |
| 누락된 프로퍼티 | Property 'x' does not exist |
| 배열 범위 초과 | Array index out of bounds |
| 정수가 아닌 배열 인덱스 | Array index must be an integer |
| 문자열 인덱스 범위 초과, 또는 정수가 아님 | String index out of bounds, String index must be an integer |
| 1 이상의 정수가 아닌 `SUBSTRING`/`SLICE`의 start | SUBSTRING() start must be an integer of 1 or more |
| 0 이상의 정수가 아닌 `SUBSTRING`의 length 또는 `SLICE`의 count | SUBSTRING() length must be an integer of 0 or more (SLICE() count must be …) |
| 루프 제한 초과 | Loop exceeded maximum iterations (1000) |
| multi 블록 내 전역 쓰기 (워커 또는 monitor 감시 쓰레드) | Cannot assign to global variable '::x' inside multi block |
| 지역 스코프에서 :: 없이 전역 접근 | Variable 'x' is not defined in local scope. Use ::x to access the global variable |
| multi 외부에서 thread | thread can only be used inside multi blocks |
| 결과 키 중복 | Duplicate result key 'x' in multi block |
| 인자 초과 | Function 'foo' expects 2 argument(s), but 3 were provided |
| 혼합 타입 정렬 | SORT() requires all elements to be the same type (number or string) |
| SORT_BY 키 없음 | Property 'x' does not exist in array element at index N |
| `HAS_KEY`/`GET`의 첫 인자가 객체도 배열도 아님 | GET() argument must be an object or an array |
| `HAS_KEY`/`GET`의 키가 문자열도 정수도 아님 | GET() keys must be strings or integers |
| 비배열 정렬 | SORT() requires an array argument |
| 범위 step이 양수가 아님 | Range step must be positive |
| 범위 경계가 숫자가 아님 | Range bounds must be numbers |
| 범위 step이 숫자가 아님 | Range step must be a number |
| 의도적 실패 | `FAIL(msg)`은 `msg` 자체를 발생 (스크립트가 정한 텍스트) |
| 비Result에 `UNWRAP` | UNWRAP() requires a Result |
| 메시지 없는 `FAIL` | FAIL() requires a message argument |
| 전부-대문자 함수 정의 | Cannot define function 'X': all-uppercase names are reserved for built-in and host functions |
| 너무 큰 정수 리터럴 | Integer literal out of range: 9007199254740992 is larger than 9,007,199,254,740,991 |
| 정수 산술 오버플로 (`+` `-` `*`, `digits` 없는 `FLOOR`/`CEIL`/`ROUND`/`TRUNC`, `SUM`) | Integer overflow: the result is outside ±9,007,199,254,740,991 |
| 표현할 수 없을 만큼 큰 소수 산술 (`+` `-` `*` `/`, `SUM`, `digits` 있는 `FLOOR`/`CEIL`/`ROUND`/`TRUNC`) | Number overflow: the result is too large to represent |
| 수가 아닌 값(`SUM`/`MAX`/`MIN`은 수의 배열도 아닌 값)을 받은 `SUM`/`MAX`/`MIN`/`ABS`/`ROUND`/`FLOOR`/`CEIL`/`TRUNC` | SUM() requires numeric arguments |
| 수를 하나도 받지 못한 `MAX`/`MIN` | MAX() requires at least one number |
| 수가 아니거나 음수인 `SLEEP` 인자 | SLEEP() requires a number argument / SLEEP() duration cannot be negative |
| `Infinity`나 `NaN`이 든 호스트 값 — 속성, 주입된 전역 변수, 호스트 내장 함수의 결과(외부 함수의 결과는 에러 Result) | rates.2 is Infinity, which ProperTee numbers cannot represent |
| 정수가 아닌 `digits` | ROUND() digits must be an integer |
| `ROUND`/`FLOOR`/`CEIL`/`TRUNC`의 세 번째 인자 | ROUND() takes at most 2 arguments |
| 올바르지 않은 `FORMAT`/`PRINTF` 서식 | FORMAT() invalid format: {:.2f} |
| `FORMAT`/`PRINTF`의 자리 표시와 값의 개수가 다름 | FORMAT() format has 2 placeholders, got 3 values |
| 숫자 모양이 아닌 `TEXT`의 모양 | TEXT() invalid pattern: '0.0.0' |
| 0부터 999까지의 정수가 아닌 `ALIGN_LEFT`/`ALIGN_RIGHT`/`ALIGN_CENTER`의 너비 | ALIGN_LEFT() width must be an integer from 0 to 999 |
| 10진수 표기가 아닌 텍스트의 `TO_NUMBER` | TO_NUMBER() cannot convert 'x' to number |
| 표현할 수 없을 만큼 큰 표기의 `TO_NUMBER` | TO_NUMBER() value out of range: 'x' |
| 읽을 수 없는 파일의 `FILE_LINES` | FILE_LINES() cannot read 'x': no such file |
| 호스트 상한을 넘는 파일의 `FILE_LINES` 배열을 통째로 사용 | FILE_LINES() 'x' is too large to use as a whole (494 MB, the limit is 64 MB) — go through it with a loop: loop line in ... do |
| 호출 뒤 바뀐 파일의 `FILE_LINES` 배열 읽기 | FILE_LINES() cannot read 'x': it was modified after FILE_LINES() was called — call FILE_LINES() again |
| 차단 구문 존재 (숨김 키워드 / 무시된 함수, 위치 무관) | 'X' is not available in this environment |
| genuine Result가 아닌 값에 `otherwise` | 'otherwise' needs a Result, but TO_NUMBER() gave a number |
| 떠나지도 변수를 설정하지도 않고 `end`에 닿은 `otherwise` 블록 | The 'otherwise' block must set 'x' or leave with continue, break, return or FAIL |
| `return`이나 멤버 대상 뒤에서 `end`에 닿은 `otherwise` 블록 | The 'otherwise' block must leave with continue, break, return or FAIL |
| import 바로 뒤가 아니거나 두 번째인 `onerror` (로드 시점) | 'onerror' must come right after the imports / A script can have only one 'onerror' |
| 함수 끝이 아니거나 두 번째인 `onstop` (로드 시점) | 'onstop' must come at the end of a function / A function can have only one 'onstop' |
| `multi` 워커나 monitor 밖의 `STOP_THREAD`/`KILL_THREAD` | STOP_THREAD() can only be used in a multi worker or monitor |
| 블록의 어떤 스레드도 가리키지 않는 `STOP_THREAD`/`KILL_THREAD` 키 | STOP_THREAD() no thread 'x' in this multi block |
| 키가 없거나, 빈 배열이거나, 문자열도 정수도 아닌 키를 받거나, 인자가 셋 이상인 `STOP_THREAD`/`KILL_THREAD` | STOP_THREAD() requires a thread key or an array of keys / STOP_THREAD() requires at least one thread key / STOP_THREAD() keys must be strings or integers / STOP_THREAD() takes at most 2 arguments |
| 값이 없거나 둘 이상인 `PROGRESS` | PROGRESS() requires a value argument |
| 다음 줄에서 시작하는 `return` 값 (로드 시점) | The value of 'return' must start on the same line |
| 같은 함수 본문에 루프가 없는 `break`나 `continue` (로드 시점) | 'break' must be inside a loop |

### 자원 한계

루프 반복 상한은 언어의 일부입니다(기본 1000, 호스트 설정 가능, `infinite`로 해제 — [무한 루프](#무한-루프) 참고). 그 밖의 자원 한계 — 재귀 깊이, 메모리 — 는 **호스트/런타임 재량**입니다: 소진하면 런이 실패하지만 정확한 에러 표면은 구현 정의입니다. 스크립트는 특정 재귀 깊이에 의존하면 안 됩니다. `FILE_LINES`의 통째 사용 상한(64 MB)과 줄 길이 상한(16 MB)도 마찬가지로 호스트가 설정할 수 있는 기본값입니다([파일을 한 줄씩 처리하기](#파일을-한-줄씩-처리하기)). JSON 글은 모든 런타임에서 고정된 1000단계 깊이까지 읽습니다([JSON 글](#json-글)).

## 변경 이력

### v0.48.0 — 루프는 컬렉션의 복사본을 돕니다

문법 변경은 없습니다. 본문이 컬렉션을 바꿀 때 루프가 무엇을 주는지 스펙에 없었고, 답은 무엇을 바꾸는지와
런타임에 따라 달랐습니다. 뒤에 나올 요소의 안쪽을 바꾸면(`a.2.x = 9`) 루프에 나타났고, 요소를 추가하면
나타나지 않았습니다. 뒤에 나올 요소를 새로 할당하면(`a.3 = 9`) JavaScript 런타임에서는 나타나고
Java에서는 나타나지 않았습니다.

- **루프는 시작할 때 만든 깊은 복사본을 돕니다.** 본문이나 본문이 부른 함수가 컬렉션을 어떻게 바꾸든
  루프에는 나타나지 않습니다. 변수는 바로 바뀌고 루프가 끝난 뒤에도 바뀐 값이 남습니다.
  [루프](#루프)를 보십시오.
- [내장 프로퍼티](#내장-프로퍼티)의 안쪽에 할당하면 그 전역 복사본에 쓴다는 것을 이제 명시합니다.
  JavaScript 런타임은 호스트의 객체에 직접 썼습니다.
- `SORT`, `SORT_DESC`, `SORT_BY`, `SORT_BY_DESC`가 문자열을 놓는 순서도 이제 명시합니다. 문자 코드
  순서입니다([문자열의 순서](#문자열의-순서)). Java 런타임과 Rust 런타임은 이미 그랬습니다. JavaScript
  런타임은 컴퓨터의 언어 설정을 따랐기 때문에, 같은 스크립트가 Java에서는 `Banana, apple`을,
  JavaScript에서는 `apple, Banana`를 주었고, 한글이 영어 앞에 오는지 뒤에 오는지도 컴퓨터마다
  달랐습니다.

기존 스크립트와 호스트에서 달라지는 점:

- 본문이 뒤에 나올 요소를 바꾸고 그 값을 루프 변수에서 읽던 스크립트는 이제 시작할 때의 값을 얻습니다.
  지금의 값은 컬렉션에서 읽습니다: `a.$i`.
- 프로퍼티로 준 객체에서 스크립트가 바꾼 값을 읽던 JavaScript 런타임의 호스트는 더 이상 그 값을 볼 수
  없습니다. 호스트에 알릴 것은 스크립트가 반환합니다. 반대로 호스트가 실행 중에 그 객체의 안쪽을 바꿔도
  스크립트에는 보이지 않습니다. 지금의 값은 호스트 함수로 줄 수 있습니다.
- JavaScript 런타임에서는 대소문자가 다르거나, 악센트·기호·여러 문자가 섞인 문자열의 정렬 순서가
  달라집니다.

Java 25 런타임과 JavaScript 런타임이 이를 구현합니다. Rust 런타임은 뒤따르고, 동결된 Java 7/8 런타임은
그대로입니다.

### v0.47.0 — module도 다른 module을 import할 수 있습니다

문법 변경은 없습니다. import된 소스에는 import가 있을 수 없어서, 다른 module이 필요한 module은 그 함수를
복사하거나 Entry가 둘을 모두 불러 값을 옮겨 주어야 했습니다.

- **import된 소스도 자기 import를 가질 수 있으며** 깊이에 제한이 없습니다.
  [Module의 import](#module의-import)를 보십시오.
- **각 module/version은 한 run에 하나뿐**이며, 누가 import하든 같으므로 전역을 함께 씁니다. 버전을 생략한
  import는 한 run 안에서 늘 같은 버전입니다.
- **Alias는 import를 쓴 소스에서만 보입니다.**
- **순환 import는 첫 statement 전에 거부합니다**: `Circular import: report -> util.config -> report`.

기존 스크립트와 호스트에서 달라지는 점:

- 이전에 실행되던 스크립트는 모두 그대로 실행됩니다. `Imported module '...' cannot contain import
  statements`로 거부되던 run이 이제 시작됩니다.
- Module이 자기가 import하지 않은 alias를 부르면 Entry와 같이 `Unknown module alias '...'`입니다. 전에는
  `Imported modules cannot call entry import aliases`였습니다.
- 호스트의 module resolver는 module의 import에 대해서도 호출되며, module id와 요청 버전마다 한 번입니다.

Java 25 런타임과 JavaScript 런타임이 이를 구현합니다. Rust 런타임은 뒤따르고, 동결된 Java 7/8 런타임은
import를 구현하지 않습니다.

### v0.46.0 — `LIST_DIR`: 종류와 숨김 항목 옵션

문법 변경 없음. `LIST_DIR`과 `LIST_DIR_NAMES`는 모든 항목을 나열했습니다. 그래서 디렉터리의 폴더만,
또는 파일만 필요한 스크립트는 루프에서 항목마다 `type`을 검사했고, `.git`이나 `.DS_Store`가 필요
없는 스크립트는 이름을 일일이 검사했습니다.

- **호환되지 않는 변경: 숨김 항목이 빠집니다.** 이름이 점으로 시작하는 항목은 `{"hidden": true}`일
  때만 나열됩니다. 지금까지는 언제나 나열됐습니다.
- **두 함수 모두 마지막 인자로 객체 `options`를 받습니다**:
  `LIST_DIR(".", "*.png", {"type": "file"})`. `type`은 `"file"`, `"dir"`, `"link"` 중 하나이거나
  쉼표로 구분한 여러 개(`"dir, file"`)이고, `hidden`은 불리언입니다.
- 앞에 `pattern`이 없어도 됩니다: `LIST_DIR(path, {"type": "dir"})`.

[나열 옵션](#나열-옵션) 참고. 기존 스크립트에서 찾아볼 것: 점으로 시작하는 이름까지 나열해야 하는
곳은 — 점으로 시작하는 패턴(`".env*"`)도 포함해 — `{"hidden": true}`가 필요합니다. 없어도 실패하지
않고 그 항목들이 나오지 않을 뿐입니다. 무시되던 세 번째 인자는 이제 옵션으로 읽습니다. Java 25
런타임이 구현합니다. JavaScript 런타임에는 파일 시스템이 없고, 그 playground는 v0.45.0에 머뭅니다.
Rust 런타임이 뒤따르며, 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.45.0 — 스레드의 진행 상황: `PROGRESS`

새 내장 함수 하나와 monitor의 스레드 정보에 새 필드 하나; 문법 변경 없음. monitor는 워커가 실행
중이라는 것과 워커가 시작한 `SHELL` 명령의 최신 출력 한 줄은 볼 수 있었지만, 워커 자신의 코드가
어디까지 왔는지는 전혀 볼 수 없었습니다: 워커는 전역 변수를 쓸 수 없고, 그 값은 끝날 때에야
도착합니다. 진행 상황을 보여 주어야 하는 스크립트는 언어 밖으로 나가야 했습니다 — 출력하거나,
monitor가 읽을 파일을 썼습니다.

- **`PROGRESS(value)`**는 `value` — 어떤 값이든 — 를 호출한 스레드의 진행 상황으로, 앞의 값을
  대신해 보관하고 `{}`를 반환합니다.
- **monitor의 스레드 정보에 `progress` 필드가 생깁니다**, `state` 다음에: 워커가 마지막으로 준
  값이고, 한 번도 주지 않았으면 `{}`입니다. 객체는 이제
  `{id, key, functionName, state, progress, returnValue, shell}`입니다.
- **monitor 본문에서 `PROGRESS`는 그 블록을 실행하는 스레드의 진행 상황**이므로, monitor는 자기가
  센 것을 자기 블록을 둘러싼 블록에 넘겨줄 수 있습니다.
- **`multi` 블록 밖에서는 메인 스레드의 진행 상황**이며, 읽는 monitor는 없고 호스트가 보여 줄 수
  있습니다.
- 규칙은 [스레드 진행 상황](#스레드-진행-상황)에 있습니다.

기존 스크립트와 호스트에서 바뀌는 것:

- 스레드 정보 객체를 통째로 출력하거나 비교하거나 순회하는 monitor는 새 필드를 만납니다. 필요한
  필드를 이름으로 읽는 monitor는 영향이 없습니다.
- `PROGRESS`는 인터프리터 디스패치 이름입니다: 이 이름으로 호스트 외부 함수를 등록하면 호스트 API
  에러입니다([이름 해석](#이름-해석)).
- 실행의 스레드를 나열하는 호스트는 스레드마다 진행 상황을 보여 줄 수 있습니다.

바뀌지 않은 것: `multi ... end` 뒤의 결과 컬렉션, 그리고 스레드의 순수성 — 워커는 다른 워커의
어떤 것도 보지 못하며, 진행 상황도 마찬가지입니다.

Java 25 런타임과 JavaScript 런타임이 이를 구현합니다. Rust 런타임이 뒤따르며, 동결된 Java 7/8
런타임은 구현하지 않습니다.

### v0.44.0 — 파일 인코딩: 목록은 닫혀 있습니다

문법 변경 없음. v0.43.0은 모든 런타임이 아는 인코딩 여섯을 정하고 런타임이 더 알 수 있게 했습니다.
그래서 스크립트가 쓸 수 있는 인코딩과 그 이름이 어느 런타임에서 실행되느냐에 달려 있었습니다. Java
런타임은 JDK의 charset 가운데 ASCII를 그대로 두는 것 백여 개를 JDK의 별칭으로 모두 받았고
(`Shift_JIS`, `GBK`; `l1`, `euckr`, `ksc5601`), Rust 런타임은 여섯을 그 별칭들로 받았으며,
JavaScript playground는 여섯을 스펙의 이름으로만 받았습니다.

- **인코딩은 여섯뿐입니다**: `UTF-8`, `US-ASCII`, `ISO-8859-1`, `windows-1252`, `EUC-KR`, `CP949`.
  어떤 런타임도 다른 인코딩을 받지 않습니다. [파일 인코딩](#파일-인코딩) 참고.
- **이름은 표의 열하나뿐입니다** (대소문자는 가리지 않습니다): `UTF-8`/`UTF8`, `US-ASCII`/`ASCII`,
  `ISO-8859-1`/`LATIN1`, `windows-1252`/`CP1252`, `EUC-KR`, `CP949`/`MS949`. 어떤 런타임도 이
  인코딩들을 다른 이름으로 받지 않습니다.
- **그 밖의 이름은 어떤 런타임도 모르는 이름이 내던 에러 그대로입니다**:
  `READ_FILE() unsupported encoding 'Shift_JIS'`. 목록에 없는 인코딩의 파일도 `ISO-8859-1`로는
  바이트 그대로 읽고 다시 쓸 수 있습니다.

런타임이 스펙이 요구한 것보다 더 받던 곳에서만 동작이 바뀝니다: Java 런타임(0.57.0, 0.58.0)이나 Rust
런타임(0.8.0)에서 다른 인코딩의 이름을 주었거나 여섯 인코딩을 다른 이름으로 준 스크립트는 이제 error
Result를 받습니다. Java 25 런타임이 구현합니다. JavaScript playground는 이미 정확히 이것만
받았습니다. Rust 런타임이 뒤따르며, 동결된 Java 7/8 런타임에는 파일 인코딩이 없습니다.

### v0.43.0 — 파일 인코딩: UTF-8이 아닌 파일 읽고 쓰기

문법 변경 없음. 모든 텍스트 파일은 UTF-8이었습니다. 그래서 오래된 시스템이 다른 인코딩으로 쓴
파일은 읽을 수 없었고 — 실패하거나 깨져서 들어왔습니다 — 그런 시스템이 읽을 파일을 쓸 방법도
없었습니다.

- **`READ_FILE`, `READ_LINES`, `FILE_LINES`, `WRITE_FILE`, `WRITE_LINES`, `APPEND_FILE`이 마지막
  인자로 파일의 인코딩을 받습니다**: `READ_FILE(path, "EUC-KR")`,
  `WRITE_FILE(path, text, "EUC-KR")`, `READ_LINES(path, "CP949")`. 주지 않으면 전처럼 UTF-8입니다.
  [파일 인코딩](#파일-인코딩) 참고.
- **모든 런타임이 `UTF-8`, `US-ASCII`, `ISO-8859-1`, `windows-1252`, `EUC-KR`, `CP949`를 알고**, 더
  알 수도 있습니다. `ISO-8859-1`은 어떤 파일이든 읽고 바이트 그대로 다시 씁니다. ASCII 텍스트가
  ASCII와 같은 바이트가 아닌 인코딩 — `UTF-16`, `UTF-32`, EBCDIC — 은 받지 않습니다:
  `READ_FILE() unsupported encoding 'UTF-16'`.
- **바뀌거나 빠지는 것은 없습니다.** 인코딩으로 유효하지 않은 파일은 읽지 않습니다:
  `READ_FILE() cannot read '/data/legacy.txt': line 3 is not valid EUC-KR`. 인코딩에 없는 문자가 든
  텍스트는 쓰지 않고, 파일은 그대로 남습니다:
  `WRITE_FILE() cannot write '/data/out.txt': '한' (U+D55C) is not in ISO-8859-1`.
- **UTF-8도 같습니다.** 유효한 UTF-8이 아닌 파일을 `READ_FILE`과 `READ_LINES`가 어떻게 하는지는
  런타임에 맡겨져 있었습니다. 이제 위의 error Result입니다(`line 3 is not valid UTF-8`).
  `FILE_LINES`에서는 이미 런타임 에러였습니다.

마지막 인자를 하나 더 넘기던 호출만 동작이 바뀝니다. 그 인자는 무시되었습니다. Java 25 런타임이
구현합니다. JavaScript 런타임에는 파일 시스템이 없고, playground가 가상 파일 위에 구현합니다. Rust
런타임이 뒤따르며, 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.42.0 — `LIST_DIR`: 이름 패턴 여러 개를 하나로

문법 변경 없음. `LIST_DIR`과 `LIST_DIR_NAMES`는 glob 하나만 받았습니다. 그래서 디렉터리의 `.txt`
파일과 `.png` 파일을 함께 얻으려면 중괄호 형태 `"*.{txt,png}"`로 쓰거나 — 한 군데만 다른 패턴에만
맞는 방법입니다 — 디렉터리를 두 번 나열해 두 배열을 이어야 했습니다.

- **`pattern`에 패턴 여러 개를 `,`나 `;`로 구분해 넣을 수 있습니다**:
  `LIST_DIR("/some", "*.txt, *.png")`. 이름이 그중 하나에라도 맞는 항목이 남고, 이름순으로 한 번만
  나열됩니다.
- 구분자 바로 앞뒤의 공백은 어느 패턴에도 속하지 않습니다. `{...}`와 `[...]` 안에서는 아무것도
  패턴을 나누지 않으므로 `"*.{txt,png}"`는 전처럼 동작합니다.
- 그중 하나가 비어 있으면(`"*.txt,"`) 빈 `pattern`처럼 error Result입니다.

[디렉터리 나열하기](#디렉터리-나열하기) 참고. 패턴에서 `{...}`와 `[...]` 밖의 `,`나 `;`을 이름의 그
문자에 맞추는 데 쓰던 스크립트만 동작이 바뀝니다: 그 자리에서 이제 두 패턴을 나누므로 `\,`나 `\;`로
씁니다. Java 25 런타임이 구현합니다. JavaScript 런타임에는 파일 시스템이 없고, playground가 가상 파일
위에 구현합니다. Rust 런타임이 뒤따르며, 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.41.0 — `null`은 빈 객체입니다

호환되지 않는 변경입니다. `null`은 일곱 번째 타입이었습니다(스펙 v0.8.0): 함수가 반환할 수 있고,
자기 자신과만 같으며, 쓰는 곳마다 실패하는 값이어서 — JSON을 읽는 스크립트는 쓸 때마다 먼저
검사해야 했습니다. 그래서 `null`은 `{}` 옆의 두 번째 "값 없음"이 되었는데, 이 언어는 그것을 두지
않으려고 만든 언어입니다.

- **`null`은 빈 객체 `{}`를 JSON이 쓰는 방식으로 적은 것입니다**
  ([`null`은 빈 객체입니다](#null은-빈-객체입니다)). 타입은 다시 6가지입니다. `null == {}`는
  `true`이고 `TYPE_OF(null)`은 `"object"`입니다.
- **`{}`에서 되는 것은 `null`에서도 됩니다.** `LEN(null)`은 `0`; `KEYS`, `VALUES`, `ENTRIES`는
  `[]`; `HAS_KEY(null, "k")`는 `false`이고 `GET(null, "k")`는 없는 것입니다; `null`을 도는 loop는
  한 번도 돌지 않습니다; `MERGE`와 `REMOVE_KEY`가 받습니다. 모두 런타임 에러였습니다.
- **멤버를 쓸 수 있습니다**: `a = null` 뒤에 `a.name = "Alice"`는 보통 객체
  `{ "name": 'Alice' }`가 됩니다. 전에는 `Property 'name' does not exist`였습니다.
- **밖으로 쓰이는 모양만 다릅니다.** `PRINT`, `TO_STRING`, 문자열 연결, `JSON_FORMAT`,
  `WRITE_JSON_FILE`은 전처럼 `null`이라고 쓰고, 이 표기는 대입·인자·반환값·컨테이너를 거쳐도 값을
  따라갑니다. 그래서 JSON은 전처럼 왕복하고, 멤버를 하나씩 옮겨도 그렇습니다. 둘은
  `JSON_FORMAT(v) == "null"`로 구분합니다.
- **`{}`에서 실패하는 것은 `null`에서도 실패하고, 메시지는 객체라고 부릅니다**:
  `Condition requires a boolean value. Got object`(전에는 `Got null`),
  `Addition requires numeric or string operands. Got object + number`,
  `'otherwise' needs a Result, but x is an object`(전에는 `x is null`). `Cannot iterate over null`은
  없어졌습니다. `null`의 멤버를 읽으면 전처럼 `Property 'name' does not exist`입니다.
- **`null`을 반환하는 함수는 값을 반환하지 않은 것입니다.** `{}`를 반환하는 함수와 같고, 부른
  쪽은 검사할 것이 없습니다. 그래서 `null`을 반환하는 `onstop` 블록은 항목에 멈춤의 메시지를
  남깁니다.

마이그레이션: 로드 시점에 실패하는 것은 없으니 다음 셋을 찾아보세요. `x == null`은 이제 `{}`에도
`true`이고, `x == {}`는 `null`에도 `true`입니다: 둘을 `==`로 구분하던 스크립트는
`JSON_FORMAT(x) == "null"`로 묻습니다. `TYPE_OF(x) == "null"`은 `true`가 되는 일이 없습니다:
`x == null`로 씁니다. `null`에서 에러로 멈추는 것에 기대던 스크립트 — `null`을 도는 loop, `null`의
`LEN` — 는 이제 빈 채로 계속 갑니다. 그 밖에 달라진 것은 모두 전에는 에러였습니다.

Java 25 런타임과 JavaScript 런타임이 이를 구현합니다; Rust 런타임이 뒤따르고, 동결된 Java 7/8
런타임은 구현하지 않습니다.

### v0.40.0 — `onerror`와 `onstop`: 한 단어로, 일어난 일에 이름을 붙여

문법 수준에서 호환되지 않는 변경입니다. `on error`와 `on stop`은 `on` 뒤에 이름이 오는 형태여서 문법은
그 자리에 어떤 단어든 받았고 — `on test do` — 로드 시점 검사만 거부했습니다: 스크립트를 로드하지 않고
문법만 검사하는 도구는 잘못을 보지 못했습니다.

- **`onerror 이름 do ... end`**와 **`onstop 이름 do ... end`**는 각각 한 단어의 예약어이므로, 파서가
  `on error do`, `on stop do`, `on test do`를 직접 거부합니다. `on`은 더 이상 예약어가 아닙니다:
  `on`이라는 변수와 `config.on`이 다시 동작합니다. `error`와 `stop`은 계속 이름입니다.
- **이름이 일어난 일을 받습니다**: `onerror` 뒤에서는 에러 — `message`, `line`, `column`, `source` —
  를, `onstop` 뒤에서는 멈춤의 메시지를 받습니다. 생략할 수 있습니다.
- **`STOP_THREAD(keys, [reason])`와 `KILL_THREAD(keys, [reason])`**: `keys`는 키 하나나 키 배열이며
  — 한 번의 호출이 가리키는 스레드는 같은 순간에 멈추고, 호출을 루프로 되풀이하면 그렇지 않습니다 —
  `reason`은 멈춤의 메시지입니다. 이유가 없으면 메시지는 누가 멈췄는지 말합니다: `Stopped by thread
  'k'`, `Stopped by the monitor`, `Stopped by the host`, `Stopped because thread 'k' was stopped`.
- **멈춘 항목이 이유를 말합니다**: 값은 `onstop` 블록이 돌려준 것이고, 없으면 — 아무것도 돌려주지 않은
  블록, kill된 스레드, 시작 전에 멈춘 스레드 — 멈춤의 메시지입니다. 전에는 `{}`였습니다.
- **스레드 함수가 끝나는 곳도 멈춤 지점입니다**(릴리스 뒤에 명시, 픽스처 191): 스레드가 마지막
  문장이나 `return`에서 요청한 멈춤은 스레드를 멈춘 것으로 끝냅니다. `onstop` 블록이 끝나는 곳도
  블록이 스스로 요청한 `KILL_THREAD`에 대해 멈춤 지점입니다. 멈춤을 요청한 문장의 에러는 여전히
  스레드를 그 에러로 끝냅니다. 런타임들은 함수의 return이
  이기게 두어서 `return STOP_THREAD("me", "giving up")`이 이유도 `onstop` 블록도 없이 `"done"`으로
  끝났습니다.
- **`_ERROR`는 없어졌습니다.** 런타임이 더 이상 설정하지 않으며, 평범한 이름입니다.
- 로드 시점 거부 메시지는 `'onerror' must come right after the imports`,
  `A script can have only one 'onerror'`, `'onstop' must come at the end of a function`,
  `A function can have only one 'onstop'`입니다. `Expected 'error' or 'stop' after 'on'`은
  없어졌습니다: 다른 단어는 파서가 보고합니다.

옮기는 법: `on error do`는 `onerror failure do`로, `_ERROR.message`는 `failure.message`로 — 이름은
스크립트가 정합니다 — 씁니다. 핸들러가 부른 함수가 `::_ERROR`를 읽었다면 에러를 넘겨주거나
`::failure`를 읽습니다. `on stop do`는 `onstop do`로 씁니다. `STOP_THREAD("a", "b")`는 이제 `a`를
이유 `"b"`로 멈추므로 `STOP_THREAD(["a", "b"])`로 씁니다. 멈춘 항목에서 `{}`를 찾던 스크립트는 그
자리에서 메시지를 봅니다. 이 변경 때 두 형태를 쓴 운영 스크립트는 없었습니다.

Java 25 런타임, JavaScript 런타임, Rust 런타임이 이를 구현합니다; 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.39.0 — 스레드 멈추기: `STOP_THREAD`, `KILL_THREAD`, 그리고 `on stop`

새 내장 함수 둘과 함수 끝의 블록 하나; 문법 변경 없음. 스레드는 다른 스레드를 끝낼 수 없었습니다:
`multi` 블록의 작업 하나가 실패해도 그 작업에 기대던 작업은 여전히 시작했고, 실행 중인 작업은
기다릴 수밖에 없었습니다 — 워커는 다른 스레드를 볼 수 없고, 감시 쓰레드는 지켜볼 수만 있었습니다.

- **`STOP_THREAD(key, ...)`**는 워커나 monitor에서 블록의 스레드를 끝냅니다. `limit` 아래 차례를
  기다리던 스레드는 시작하지 않고, 실행 중인 스레드는 다음 멈춤 지점 — `SLEEP`은 바로, `SHELL`
  명령은 kill — 에서 그 함수의 `on stop` 블록을 거쳐 끝납니다.
- **`KILL_THREAD(key, ...)`**는 같은 방식으로, 블록 없이 끝냅니다.
- **`on stop do ... end`**는 함수의 마지막 문장으로, `STOP_THREAD`가 그 함수를 실행하는 스레드를
  끝낼 때 함수의 scope에서 실행됩니다; `return value`가 항목의 값이 됩니다.
- **새 항목 status** `"stopped"`, `ok`는 false.
- 규칙은 [스레드 멈추기](#스레드-멈추기)에 있습니다.

기존 스크립트와 호스트에서 바뀌는 것:

- `on` 뒤에 `error`도 `stop`도 아닌 단어가 오면 `Expected 'error' or 'stop' after 'on'`으로
  거부됩니다(이전에는 `Expected 'error' after 'on'`).
- `STOP_THREAD`와 `KILL_THREAD`는 인터프리터 디스패치 이름입니다: 둘 중 어느 이름으로든 호스트
  외부 함수를 등록하면 호스트 API 에러입니다([이름 해석](#이름-해석)).
- 실행의 스레드를 나열하는 호스트는 스레드가 끝나는 새 방식, stopped를 봅니다.

바뀌지 않은 것: 실행 전체의 멈춤은 전처럼 모든 스레드를 바로 끝내며 `on stop`을 실행하지 않습니다;
워커의 에러는 여전히 그 항목이고 실행은 계속됩니다. 스레드는 여전히 다른 스레드의 변수를 볼 수도
바꿀 수도 없고, 끝낼 수만 있습니다.

Java 25 런타임, JavaScript 런타임, Rust 런타임이 이를 구현합니다; 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.38.0 — 없을 수도 있는 데이터: 키를 따라가는 `HAS_KEY`, 그리고 `GET`

새 내장 함수 하나와 넓어진 `HAS_KEY`; 문법 변경 없음. `a.b.c.d`를 읽을 수 있는지 알아내려면 단계마다
확인해야 했습니다 — `HAS_KEY(a, "b") and TYPE_OF(a.b) == "object" and …`. `HAS_KEY`는 객체 하나만
보았고 다른 것에는 실패했으며, 없는 멤버를 읽는 것은 `otherwise`가 받지 않는 런타임 에러이기
때문입니다.

- **`HAS_KEY(obj, key, ...)`**는 여러 키를 중첩된 데이터 안으로 따라가며, 모든 단계가 있을 때만
  `true`입니다. 숫자·문자열·불리언·`null` 안으로 들어가는 단계는 에러가 아니라 `false`입니다.
- **`GET(obj, key, ...)`**은 같은 방식으로 읽고 Result를 돌려줍니다: 그 자리에 있는 것 — 객체와
  배열 포함 — 을 담은 `ok`, 또는 처음으로 없는 단계를 알리는 `error`입니다
  (`GET() b.c.d does not exist`). `otherwise`와 함께 쓰면 fallback을 주며 읽습니다:
  `timeout = GET(config, "http", "timeout") otherwise 30`.
- 정수 키는 배열의 위치이고, `obj`는 배열일 수 있습니다.
- 규칙은 [없을 수도 있는 데이터](#없을-수도-있는-데이터)에 있습니다.

이미 있는 `HAS_KEY` 호출에서 바뀌는 것:

- 두 번째 뒤의 인자는 무시되어, `HAS_KEY(a, "b", "c")`는 `"b"`만 보고 답했습니다. 이제 그 인자들도
  따라갑니다.
- `obj`가 배열이거나 `key`가 정수이면 런타임 에러였습니다; 이제 답을 줍니다. 남은 두 에러는
  `HAS_KEY() argument must be an object or an array`(전에는 `… must be an object`)와
  `HAS_KEY() keys must be strings or integers`(전에는 `HAS_KEY() requires a string argument`)입니다.

바뀌지 않는 것: 없는 멤버를 읽는 것은 여전히 런타임 에러이고, `otherwise`는 여전히 Result만 보므로
`a.b.c.d otherwise 0`은 접근에서 멈춥니다. 호스트가 `GET`이라는 이름으로 등록한 외부 함수는 다른
카탈로그 내장 함수처럼 새 내장 함수를 대체합니다([이름 해석](#이름-해석)). Java 25 런타임과
JavaScript 런타임이 이를 구현합니다; 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.37.0 — `on error`, `otherwise`, 그리고 함께 오는 규칙

문법 차원에서 약간 breaking. 실패는 두 가지 방식으로 스크립트에 닿으며, 이제 각각 자기 도구가
있습니다([실패 다루기](#실패-다루기)). import 바로 뒤의 `on error do ... end`는 멈추는 실행에
기록하고 알리고 보고할 한 곳을 줍니다; try/catch가 아니며 다시 이어지는 것은 없습니다. 문장 끝의
`otherwise`는 왼쪽 Result가 실패했을 때 대신 쓸 값이나 할 일을 말합니다: 값, `continue`, `break`,
`return`, 또는 실패에 이름을 붙이는 블록. `UNWRAP`은 반드시 있어야 하는 값을 위해 그 곁에 남습니다.

- **예약어.** `on`과 `otherwise`가 예약어가 됩니다. `elseif`(v0.9.0), `limit`(v0.19.0),
  `import`/`as`(v0.23.0)와 같은 부류입니다: 그 이름의 변수나 `config.on`은 파싱을 멈추고,
  `config."on"`은 여전히 키를 읽습니다. `error`는 이름으로 남습니다.
- **로드 시점 거부**, 첫 문장 전에, 문서 순서상 첫 위반:
  - 값이 다음 줄에서 시작하는 `return` — 줄바꿈은 문장을 끝내지 않으므로 단독 `return`이 다음 줄을
    값으로 가져갔습니다. `otherwise return`이 호출 바로 뒤에 `return`을 두면 함정이 됩니다;
  - 같은 함수 본문에 루프가 없는 `break`나 `continue` — 함수의 `break`가 호출자의 루프를 끝냈는데,
    스펙은 이를 허용한 적이 없습니다;
  - import 바로 뒤가 아닌 `on error`, 두 번째 `on error`, `error` 없는 `on`.
- **에러 위치.** 모든 런타임 에러가 위치를 가집니다: 내장 함수의 에러는 호출 위치를 가지며 (전에는
  없었음), 열은 `_ERROR.column`처럼 1부터 셉니다 (전에는 0부터 출력). 문법 에러와 호스트의 검증
  목록도 열을 1부터 셉니다.
- **Monitor.** monitor 본문의 `return`은 그 iteration을 끝내고 감시 쓰레드는 계속됩니다; Java 25
  런타임은 남은 중간 iteration을 조용히 건너뛰었고, JavaScript 런타임은 `[MONITOR ERROR] return`을
  보고했습니다. monitor 간격은 `limit`처럼 `multi` 진입 시, 설정 단계 전에 검사하므로 간격이 범위를
  벗어난 블록은 워커를 시작하지 않습니다; Java 25 런타임은 워커를 먼저 시작했습니다.
- **외부 함수.** 런타임은 호스트가 반환한 것이 무엇이든 — Result도 — 외부 호출의 Result를 만듭니다.
  레퍼런스 런타임은 늘 그랬고, JavaScript 런타임은 호스트 값을 그대로 넘겼습니다. 그 stub과
  playground의 호스트 함수도 이에 맞게 바뀌었습니다.
- **명시, 동작은 그대로:** 할당은 대상 자리보다 우변을 먼저 계산합니다; 함수는 그 정의가 실행된 뒤에
  존재하고, 같은 이름의 뒤쪽 정의가 앞쪽을 대체합니다; `multi` 설정 단계에서 `return`, 또는 블록
  바깥 루프에 대한 `break`나 `continue`는 설정 단계를 벗어나며, 모은 스레드는 시작하지 않습니다.

마이그레이션: `on`이나 `otherwise`라는 변수는 이름을 바꾸세요; `return`의 값은 같은 줄에 두거나,
단독 `return` 뒤에서 블록을 끝내세요; 호출자의 루프를 끝내던 `break`나 `continue`는 호출자가
확인하는 값으로 바꾸세요; 에러 텍스트는 1부터 센 열로, 내장 함수의 에러는 위치를 포함해 비교하세요.
호스트: 실패한 실행은 에러와 함께 핸들러가 어떻게 끝났는지를 넘깁니다([`on error`](#on-error),
호스트가 받는 것). 두 CLI 모두 실행이 완료되면 0, 실패하거나 거부되면 1로 끝나며, 에러는 늘 출력하던
곳에 출력합니다; Java 25 CLI는 런타임 에러 뒤에도 0으로 끝났습니다.

이 버전에는 JavaScript 런타임 수정도 있습니다: 정의되지 않은 `::name`을 읽으면
`Global variable 'name' is not defined`였는데, 이제 스펙의 `Variable 'name' is not defined`입니다.

Java 25 런타임과 JavaScript 런타임이 이를 구현합니다; 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.36.0 — 수는 유한함, `SUM`·`MAX`·`MIN`은 배열을 받음

파괴적 변경, 문법 변경 없음. `Infinity`와 `NaN`은 언어에 설계된 적이 없습니다 — 쓸 방법도, 확인할
방법도, 어떻게 비교되는지에 대한 규칙도 없었습니다. 그런데도 약 1.8 × 10³⁰⁸을 넘는 소수 산술은
`Infinity`를, `Infinity - Infinity`는 `NaN`을 만들었습니다. 두 런타임이 소수를 IEEE 754 double로
저장하기 때문입니다. 스펙은 나중에야 이 수들을 기록했고(v0.25.0, v0.30.0, v0.32.0), 두 런타임은
서로 다르게 다뤘습니다: `FLOOR(NaN)`은 Java 25 런타임에서 `0`, JavaScript 런타임에서 `NaN`이었고,
`NaN == NaN`은 한쪽에서 `true`, 다른 쪽에서 `false`였으며, `NaN`이 섞인 정렬은 JavaScript 런타임에서
정렬되지 않은 배열을 남겼고, `SLEEP(NaN)`은 그쪽 스크립트를 아무 말 없이 끝냈습니다. 사용자는 0으로
나누기가 늘 그랬듯이 이 수들이 생기는 곳에서 막기로 했습니다.

- 결과가 표현할 수 없을 만큼 큰 소수 산술은 런타임 에러
  `Number overflow: the result is too large to represent`입니다: `+`, `-`, `*`, `/`, `SUM`,
  `digits` 있는 `FLOOR`/`CEIL`/`ROUND`/`TRUNC`. 이제 `Infinity`나 `NaN`은 없습니다.
- `Infinity`나 `NaN`이 든 호스트 값은 들어오는 곳에서 거부됩니다: 속성이나 주입된 전역 변수는 실행이
  시작되기 전에, 외부 함수의 결과는 에러 Result로, 호스트 내장 함수의 결과는 런타임 에러로 —
  `rates.2 is Infinity, which ProperTee numbers cannot represent`.
- `SUM`, `MAX`, `MIN`은 스프레드시트의 `MIN(A1:A10)`이 범위를 받듯이 배열을 받습니다: 각 인자는
  수이거나 수의 배열이라 `MIN(prices)`가 가장 낮은 가격입니다. `SUM([])`은 `0`이고, `MAX()`와
  `MIN([])`은 `MAX() requires at least one number`로 실패합니다. 이 문구가
  `MAX() requires at least one argument`를 대신합니다. 스크립트가 아주 큰 시작값을 썼던 곳 —
  지금까지의 최솟값을 들고 도는 루프 — 이 바로 이것이었고, 넘치는 산술로는 이제 그런 값을 만들 수
  없습니다.
- 음수 시간의 `SLEEP`은 두 런타임 모두 `SLEEP() duration cannot be negative`로, 수가 아닌 값은
  `SLEEP() requires a number argument`로, 둘 다 호출 위치와 함께 실패합니다. Java 25 런타임은 0 ms
  잤고 `SLEEP() requires a numeric millisecond argument`라고 했습니다. `thread t: SLEEP(300)`로
  띄운 스레드는 이제 JavaScript 런타임에서도 잡니다. 전에는 곧바로 돌아왔습니다.

마이그레이션: `Infinity`를 일부러 계산하던 스크립트 — 보통 최솟값을 찾는 검색의 시작값 — 는 이제 그
줄에서 멈춥니다. `MIN(list)`을 쓰거나, 빈 목록에서 크게 실패하는 첫 원소(`best = list.1`)에서
시작하세요. `MAX()` 에러의 문구와 비교하던 스크립트는 새 문구에 맞춰야 합니다.

Java 25 런타임과 JavaScript 런타임이 구현합니다. 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.35.0 — `JSON_PARSE`는 표현할 수 없을 만큼 큰 수를 거부함

약간의 파괴적 변경, 문법 변경 없음. `1e999`는 올바른 JSON이지만 어떤 수로도 담을 수 없고,
`JSON_PARSE`와 `READ_JSON_FILE`은 이를 `Infinity`로 읽었습니다. 아무 말 없이 들어와서 들어온 곳과 먼
곳에서야 드러났습니다: 산술은 `Infinity`나 `NaN`이 되었고, `FLOOR`는 정수 넘침을 알렸으며, 데이터를
다시 JSON으로 쓰면 실패했습니다(스펙 v0.32.0). `TO_NUMBER`는 v0.25.0부터 이런 수를 거부해 왔습니다.

- `JSON_PARSE`와 `READ_JSON_FILE`은 표현할 수 없을 만큼 큰 수에 대해, JSON 쓰기 함수들처럼 첫 번째
  그런 수와 그 위치를 알리는 에러 Result를 돌려줍니다:
  `JSON_PARSE() value.rows.2.size is a number too large to represent`. 표현할 수 없을 만큼 작은
  수는 여전히 `0`으로 읽습니다.
- 글은 RFC 8259가 정한 JSON이어야 합니다([JSON 글](#json-글)). JavaScript 런타임은 이미 그렇게
  읽었습니다. Java 25 런타임은 `01`, `.5`, `1.`, `1.e5`, 토큰 사이의 유니코드 공백, 문자열 안의 제어
  문자, `\u+041`도 받아들였고, `1e`나 `[1, 2e]` 같은 잘못된 수, 잘못된 `\u` 이스케이프, 아주 깊은
  중첩은 에러 Result 대신 Java 예외로 실행 전체를 끝냈습니다.
- 중첩은 두 런타임 모두 1000단계까지입니다:
  `Invalid JSON: nested more than 1000 levels deep at position 1000`. 전에는 Java 25 런타임은
  스택이 넘쳤고 JavaScript 런타임은 자기 에러를 냈으며, 그 깊이는 기계마다 달랐습니다.
- 명령줄 런타임도 `-p` 속성에서 이런 수를 거부합니다. TeeBox는 실행 입력에서 이미 거부했습니다.
- 루프 반복 상한 에러는 두 런타임 모두 모든 루프에 `Use 'loop ... infinite do'`를 안내합니다. Java
  25 런타임은 모든 루프에 `loop condition infinite do`를 안내해 배열이나 객체를 도는 루프에는 맞지
  않았고, JavaScript 런타임은 조건 루프에 그렇게 안내했습니다.

마이그레이션: 이런 수를 읽던 스크립트는 `Infinity`를 받았지만, 이제 에러 Result를 받습니다. 잘못된
JSON에 대비해 이미 쓰고 있는 `res.ok` 검사나 `UNWRAP`이 그대로 처리합니다. Java 25 런타임만
받아들이던 JSON은 올바른 JSON으로 고쳐야 합니다.

Java 25 런타임과 JavaScript 런타임이 구현합니다. 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.34.0 — 위치는 범위 안의 정수여야 함

파괴적 변경, 문법 변경 없음. 뜻했을 리 없는 위치가 조용히 그럴듯한 위치로 바뀌었고, 어떻게 바뀌는지는
런타임마다 달랐습니다: `SUBSTRING("hello", 0, 3)`과 `SUBSTRING("hello", -1, 3)`은 Java 25
런타임에서 `"hel"`, JavaScript 런타임에서 `"he"`와 `"h"`였고, 배열 인덱스 `1.5`는 한쪽에서는 첫
요소를, 다른 쪽에서는 `null`을 읽었습니다. 위치를 계산하다 생긴 실수가 드러나지 않았습니다. 이제는
`nums.0`과 `READ_LINES(path, 0)`이 이미 그랬듯이, 실수가 생긴 곳에서 스크립트가 멈춥니다.

- `SUBSTRING(s, start, [length])`와 `SLICE(arr, start, [count])`: `start`는 1 이상의 정수,
  `length`나 `count`는 0 이상의 정수여야 합니다. `2.0` 같은 정합 소수도 됩니다. 에러는
  `SUBSTRING() start must be an integer of 1 or more`와
  `SUBSTRING() length must be an integer of 0 or more`이고, `SLICE()`도 `count`로 같습니다. 끝을
  넘는 것은 여전히 괜찮고 덜 나올 뿐입니다: `p`가 마지막 위치이면 `SUBSTRING(s, p + 1)`은 `""`이고,
  `SUBSTRING(name, 1, 20)`은 짧은 이름을 그대로 둡니다. 음수 `length`는 Java 25 런타임에서 `""`,
  JavaScript 런타임에서 `start` 앞의 글자들이었습니다.
- 배열과 문자열의 인덱스는 읽을 때나 대입할 때나 정수여야 합니다: `i = 1.5`일 때 `nums.$i`는
  `Array index must be an integer`로 실패합니다. Java 25 런타임은 이를 `1`로 잘랐고, JavaScript
  런타임은 `null`을 읽고 대입은 무시했습니다. 문자열은 `String index must be an integer`입니다.
- 문자열 인덱스 에러는 두 런타임 모두 `String index …`라고 말합니다. Java 25 런타임은 문자열에도
  `Array index out of bounds`와 `Array index must be a number`라고 했습니다. JavaScript 런타임의
  `must be a number` 에러는 Java 25 런타임에 없던 힌트(`, got string. Use arr.1 not arr."1"`)를
  뺍니다.

마이그레이션: 1보다 작은 start, 음수 length나 count, 소수 위치를 주던 스크립트는 이제 그 줄에서 이
에러들 중 하나로 멈춥니다. 뜻했던 start를 주세요 — `1`, 또는 계산이 그 아래로 내려갈 수 있는 곳에서는
Java 25 런타임이 하던 대로 `MAX(1, start)`. 소수가 나올 수 있는 곳에서는 `FLOOR`, `ROUND`, `TRUNC`로
정수로 만드세요. 옛 인덱스 에러 문구와 정확히 비교하던 코드는 새 문구에 맞춰야 합니다.

규칙 변경 없이 두 런타임에서 함께 고친 것: `RANDOM(min, max)`는 무작위 소수를 늘려 썼기 때문에 구간이
2⁵³을 넘으면 정수를 건너뛰었습니다 — `RANDOM(-9007199254740991, 9007199254740991)`은 홀수만
냈습니다. 이제 `min`부터 `max`까지 모든 정수가 같은 확률로 나옵니다.

Java 25 런타임과 JavaScript 런타임이 구현합니다. 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.33.0 — 정수는 9,007,199,254,740,991까지

약간의 파괴적 변경, 문법 변경 없음. v0.13.0부터 정수는 32비트, ±2,147,483,647이어서 일상적인
크기에도 모자랐습니다. 1.5 GB 파일 두 개의 크기를 더하면 `Integer overflow`였고,
`2 * 1024 * 1024 * 1024`도 그랬으며, 1 TiB는 아예 쓸 수 없었습니다. 합계를 `0` 대신 `0.0`에서
시작해야 했는데, 프로그래머가 아닌 사람이 알 이유가 없는 요령입니다. 이제 정수는
±9,007,199,254,740,991(2⁵³ − 1)까지입니다. 모든 정수가 소수로도 정확한 가장 넓은 범위이고, JSON을
읽는 프로그램들이 똑같이 읽는 범위입니다. [정수 범위](#정수-범위-스펙-v0130-v0330에서-확대) 참고.

- 리터럴, `+`, `-`, `*`, `SUM`, `digits` 없는 `FLOOR`/`CEIL`/`ROUND`/`TRUNC`가 새 범위를 따릅니다.
  범위가 대칭이므로 단항 `-`와 `ABS`는 더 이상 오버플로하지 않습니다. `SUM`은 `+`처럼 중간 합계를
  검사합니다.
- 에러가 한계를 알려 줍니다: `Integer overflow: the result is outside ±9,007,199,254,740,991`,
  `Integer literal out of range: 9007199254740992 is larger than 9,007,199,254,740,991`. 이전에는
  `Integer overflow`와 `Integer literal out of range: …`였습니다.
- `MILTIME()`, `FILE_INFO`의 `size`와 `modified`, `LIST_DIR`의 `size`, 정수 텍스트에 대한
  `JSON_PARSE`와 `TO_NUMBER`는 32비트를 넘으면 소수를 주던 것을, 이제 범위 안이면 정수로 줍니다.
- `RANDOM(min, max)`는 범위 안 어디든 정수 경계를 받습니다. Java 25 런타임은 32비트를 넘는 경계를
  2,147,483,647로 잘랐습니다. 이제 경계가 범위 안의 정수가 아니면
  (`RANDOM() bounds must be integers within ±9,007,199,254,740,991`) 실패합니다 — Java 25 런타임은
  소수부를 0 쪽으로 잘라 `RANDOM(1.2, 1.5)`가 `1`이었고, JavaScript 런타임은 소수를 돌려주었습니다.
  `min`이 `max`보다 커도(`RANDOM() min cannot be greater than max`) 실패합니다 — Java 25 런타임은
  경계 밖의 수를 돌려주었습니다.
- 32비트를 넘는 `SUBSTRING`과 `SLICE`의 위치는 끝을 넘는 다른 위치처럼 끝에 맞춰집니다. Java 25
  런타임은 값이 한 바퀴 돌아 빈 결과를 냈습니다.

마이그레이션: 2³¹과 2⁵³ 사이에서 오버플로로 멈추던 스크립트는 이제 계속 실행됩니다. 32비트를 넘어
소수였던 값 — `MILTIME()`, 2 GiB가 넘는 파일 크기, 2,147,483,647보다 큰 JSON 정수 — 은 이제
정수이므로, 그 값의 산술은 새 범위로 검사됩니다: `MILTIME() * 1000000`(나노초)은 이제 오버플로이고,
`MILTIME() * 1000000.0`은 소수로 계산합니다. 옛 에러 문구와 정확히 비교하던 코드는 새 문구에 맞춰야
합니다. `0.0`에서 시작한 합계는 그대로 동작합니다.

Java 25 런타임과 JavaScript 런타임이 구현합니다. 동결된 Java 7/8 런타임은 구현하지 않습니다.
JavaScript 런타임은 아직 `1000000.0` 같은 정합 소수를 정수로 다루므로
([정수·소수 구분은 명목적](#정수소수-구분은-명목적-스펙-v0140)), 범위를 넘으면 Java 25 런타임이
소수로 계산하는 곳에서 오버플로를 알립니다.

### v0.32.0 — JSON에는 `Infinity`와 `NaN`이 없음

약간의 파괴적 변경, 문법 변경 없음. 수의 범위를 넘는 소수 산술은 `Infinity`나 `-Infinity`가 되고
`Infinity - Infinity`는 `NaN`이 되지만, JSON에는 이 수들을 쓸 방법이 없습니다. 지금까지는 런타임마다
제 방식대로 썼고, 둘 다 JSON이 아니었습니다:

- Java 25 런타임은 JSON 리더가 거부하는 토큰 `Infinity`, `-Infinity`, `NaN`을 썼습니다.
  `READ_JSON_FILE`도 이를 거부해서, `WRITE_JSON_FILE`이 방금 쓴 파일을 다시 읽을 수 없었습니다.
- JavaScript 런타임은 `null`을 썼습니다. 수가 아무 말 없이 다른 값으로 바뀌었고, 언어는 스스로
  `null`을 만들지 않는다는 원칙과도 맞지 않았습니다([암묵적 null 없음](#값과-타입)).

이제 `JSON_FORMAT`, `WRITE_JSON_FILE`, 문자열이 아닌 HTTP 요청 본문은 첫 번째로 만난 그런 수와 그
위치를 알리는 런타임 에러로 실패합니다:
`JSON_FORMAT() value.rows.2.rate is Infinity, which JSON cannot represent`. `WRITE_JSON_FILE`은
아무것도 쓰지 않고, HTTP 요청은 보내지 않습니다. [수와 JSON](#수와-json) 참고.

마이그레이션: 그런 값을 쓰던 스크립트는 이제 JSON이 아닌 글을 만드는 대신 그 자리에서 멈춥니다.
에러가 수의 위치를 알려 주므로 그 수가 생긴 곳을 고치면 됩니다. 수를 남기고 싶다면 `TO_STRING`으로
글자로 저장하세요. 이런 수가 없는 값은 전과 똑같이 씁니다.

Java 25 런타임과 JavaScript 런타임이 구현합니다. 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.31.0 — 숫자 모양, `TEXT`, 그리고 `ALIGN_LEFT`·`ALIGN_RIGHT`·`ALIGN_CENTER`

`FORMAT`·`PRINTF`의 자리 표시만 파괴적 변경, 내장 함수 네 개 추가, 문법 변경 없음. v0.30.0의 자리
표시는 Python 서식 규격에서 왔습니다 — `{:>10,.2f}`. 기호의 뜻을 먼저 외워야 읽을 수 있어서,
프로그래머가 아닌 사람도 읽을 수 있어야 하는 언어에 맞지 않았습니다.

- **숫자 모양**이 `{:spec}`을 대신합니다: 자리 표시에 스프레드시트 숫자 서식의 기호로 수의 모양을
  그립니다 — `{0.00}`, `{#,##0}`, `{000}`, `{0.0%}`. [숫자 모양](#숫자-모양) 참고.
- **`TEXT(n, pattern)`**은 엑셀의 `TEXT`처럼 수 하나를 모양대로 씁니다:
  `TEXT(1234.5, "#,##0.00")` → `"1,234.50"`.
- **`ALIGN_LEFT`, `ALIGN_RIGHT`, `ALIGN_CENTER(value, width)`**는 화면 칸으로 센 너비까지 공백을
  채웁니다 — 한글 음절은 2칸. v0.30.0 자리 표시의 정렬과 폭을 이어받습니다. [글자 정렬](#글자-정렬)
  참고.
- `{}`, `{{`와 `}}`, `FORMAT`·`PRINTF`의 이름과 인자, 반올림 함수는 그대로입니다. `TEXT`나
  `ALIGN_LEFT`, `ALIGN_RIGHT`, `ALIGN_CENTER`라는 호스트 외부 함수는 다른 카탈로그 이름처럼 새 내장
  함수를 대체합니다.

마이그레이션: 서식이 붙은 v0.30.0 자리 표시는 이제 `FORMAT() invalid format: {:.2f}` 에러이므로, 출력이
조용히 바뀌는 스크립트는 없습니다.

| v0.30.0 | v0.31.0 |
|---|---|
| `{:.2f}` | `{0.00}` |
| `{:,}` | `{#,##0}` — 모양은 소수 자리를 정해야 함: `{#,##0.##}`는 두 자리까지 |
| `{:,.2f}` | `{#,##0.00}` |
| `{:05}` | 정수라면 `{00000}` — 0은 부호가 아닌 자릿수를 셈. 모양은 소수 자리도 정함 |
| `{:10}` | 수는 `ALIGN_RIGHT(value, 10)`, 그 밖의 값은 `ALIGN_LEFT(value, 10)` — v0.30.0의 기본 정렬 |
| `{:>10}`, `{:<10}`, `{:^10}` | `ALIGN_RIGHT(value, 10)`, `ALIGN_LEFT(value, 10)`, `ALIGN_CENTER(value, 10)` |
| `{:>10.2f}` | `ALIGN_RIGHT(TEXT(value, "0.00"), 10)` |

`ALIGN_*`의 너비는 화면 칸으로 셉니다. v0.30.0은 UTF-16 코드 단위로 셌으므로, 한글처럼 넓은 글자가 든
글자에는 공백이 덜 붙습니다: `FORMAT("{:>6}", "사과")`는 `"    사과"`였고, `ALIGN_RIGHT("사과", 6)`은
`"  사과"`입니다.

Java 25 런타임과 JavaScript 런타임이 구현합니다. 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.30.0 — 자릿수 반올림, `TRUNC`, 그리고 서식 출력

음수 동점의 `ROUND`만 파괴적 변경, 내장 함수 세 개 추가, 문법 변경 없음. 소수 자릿수를 정해 남길 방법이
없었습니다: `ROUND(3.48, 1)`은 두 번째 인자를 조용히 버리고 `3`을 반환했고, 곱해서 반올림하면 틀렸으며
(`FLOOR(0.29 * 100) / 100`은 `0.28`), 0 쪽으로 자르는 함수가 없었고, 끝자리 0을 보여 줄 수 없었습니다.

- **`ROUND`, `FLOOR`, `CEIL(n, [digits])`**이 남길 소수 자릿수를 받고, 새 **`TRUNC(n, [digits])`**가
  0 쪽으로 자릅니다. `PRINT`가 보여 주는 숫자를 반올림하므로 `FLOOR(0.29, 2)`는 모든 런타임에서
  `0.29`입니다. `digits`를 주면 결과는 소수이고, 세 번째 인자는 에러입니다.
  [자릿수 반올림](#자릿수-반올림) 참고.
- **`ROUND`는 동점을 0에서 먼 쪽으로 보냅니다** — `digits`가 있든 없든. `ROUND(-2.5)`는 `-2`였지만
  이제 `-3`이므로 `ROUND(-x)`는 `-ROUND(x)`입니다. 양수의 반올림은 그대로입니다.
- **`FORMAT(format, values...)`**는 `{}`와 `{:spec}` 자리 표시로 — 정렬, 폭, 0 채우기, 천 단위 쉼표,
  고정 소수 자릿수(`{:.2f}`) — 문자열을 만들고, **`PRINTF(format, values...)`**는 그것을 한 줄로
  출력합니다. [서식 출력](#서식-출력) 참고. `PRINT`는 바뀌지 않습니다: 첫 인자를 서식으로 읽으면 지금
  `PRINT("{}", x)`가 출력하는 내용이 조용히 바뀌기 때문입니다. (v0.31.0에서 `{:spec}` 자리 표시는
  숫자 모양으로 바뀌었습니다.)
- `PRINTF`는 `PRINT`처럼 인터프리터 디스패치 이름이므로, 이 이름으로 호스트 외부 함수를 등록하면 이제
  호스트 API 에러입니다. `TRUNC`나 `FORMAT`이라는 호스트 외부 함수는 다른 카탈로그 이름처럼 새 내장
  함수를 대체합니다. `PRINT`를 무시해 스크립트 출력을 막는 호스트는 `PRINTF`도 무시해야 합니다.
- JavaScript 런타임의 `SUM`, `MAX`, `MIN`, `ABS`, `FLOOR`, `CEIL`, `ROUND`가 Java 런타임이 늘 하던
  대로 인자를 검사합니다: `SUM("a", 1)`은 `"0a1"` 대신 `SUM() requires numeric arguments` 에러이고,
  `ROUND()`는 `NaN` 대신 `ROUND() missing argument 1`입니다.

마이그레이션: 두 정수의 정확히 중간인 음수의 `ROUND`만 바뀝니다 — `ROUND(-0.5)`, `ROUND(-1.5)`,
`ROUND(-2.5)`는 이제 `-1`, `-2`, `-3` — 그리고 에러 없이 바뀌므로 음수를 반올림하는 스크립트를
확인하세요. `ROUND`, `FLOOR`, `CEIL`에 두 번째 인자를 넘기던 스크립트는 정수를 받고 있었지만, 이제
그만큼의 소수 자릿수를 받습니다. Java 25 런타임과 JavaScript 런타임이 구현합니다. 동결된 Java 7/8
런타임은 구현하지 않습니다.

### v0.29.0 — 정규식 매치를 객체로, 그리고 `REGEX_FIND_ALL`

`REGEX_FIND`만 파괴적 변경, 내장 함수 하나 추가, 문법 변경 없음. `REGEX_FIND`는
`[전체매치, 그룹1, …]`을 반환했기 때문에, 1부터 세는 언어에서 그룹 1이 `.2`였습니다. 첫 매치만 위치
없이 돌려주었고, 이름 붙은 그룹은 이름을 잃었습니다.

- **`REGEX_FIND(s, pattern)`**은 첫 매치를 매치 객체 `{match, position, groups, named}`로
  반환합니다 — `groups.N`이 그룹 N이고, `named`에 이름 붙은 그룹이 이름으로 들어갑니다. 매치가
  없으면 `{}`입니다.
- **`REGEX_FIND_ALL(s, pattern)`**은 모든 매치를 왼쪽부터 겹치지 않게 찾아 매치 객체의 배열로
  반환합니다(매치가 없으면 `[]`).
- 새 [정규식](#정규식) 절이 매치 객체, 검색 순서와 빈 매치를 고정합니다. 두 런타임의 패턴 엔진이 다른
  점도 — 기본 다국어 평면 밖의 문자를 포함해 — 어느 쪽도 바꾸지 않고 문서로 밝힙니다.
- `MATCHES`, `REGEX_FIND`, `REGEX_FIND_ALL`은 두 런타임에서 같은 에러를 냅니다:
  `REGEX_FIND() requires a string argument`, `REGEX_FIND() invalid regex pattern: <pattern>`.

마이그레이션: `res.1`은 `res.match`가 되고, 그룹 — `res.2`, `res.3`, … — 은 `res.groups.1`,
`res.groups.2`, …(또는 `res.named.name`)가 됩니다. 이런 예전 접근은 `Property '1' does not exist` 등으로
실패하지만, 실패하지 않는 쓰임이 세 가지 있습니다: `loop v in res`는 이제 네 필드를 돌고,
`"…" + res`는 객체의 텍스트를 이어 붙이며, `LEN(res)`는 4입니다. 매치가 없는지 `res == {}`로 보는
것은 그대로 동작합니다. Java 25 런타임과 JavaScript 런타임이 구현합니다. 동결된 Java 7/8 런타임은
구현하지 않습니다.

### v0.28.0 — `LIST_DIR_NAMES`가 각 항목의 종류를 알려줌

`LIST_DIR_NAMES`만 파괴적 변경, 문법 변경 없음. v0.27.0의 `LIST_DIR_NAMES`는 이름만 반환했기
때문에, 링크가 많은 큰 디렉터리에서 디렉터리와 파일을 구별해야 하는 스크립트는 링크를 모두
따라가는 느린 `LIST_DIR`로 돌아가야 했습니다. 이제 `LIST_DIR_NAMES`는 이름순으로 정렬된
`{name, type}` 객체를 반환하며, `type`은 항목 자체의 종류입니다: `"dir"`, `"file"`, 그리고 모든
심볼릭 링크는 `"link"` — 링크는 여전히 따라가지 않습니다. 이제 항목마다 확인하므로 이름만 반환하던
때보다는 다소 느리지만, 링크가 가리키는 대상은 전혀 확인하지 않습니다.

마이그레이션: v0.27.0 스크립트에서 원소를 이름으로 쓰던 곳은 그 원소의 `name` 필드를 씁니다 —
`loop entry in UNWRAP(LIST_DIR_NAMES(dir)) do PRINT(entry.name) end`. 원소를 `+`로 문자열에 이어
붙이던 곳은 실패하지 않고 객체의 텍스트가 대신 붙으므로, 그런 곳을 찾아 고쳐야 합니다. 읽을 수는
있지만 항목을 확인할 수 없는 디렉터리는 이제 `LIST_DIR`처럼 error Result를 반환합니다.
[디렉터리 나열하기](#디렉터리-나열하기) 참고. Java 25 런타임이 구현합니다. JavaScript playground는
링크가 없는 가상 파일을 같은 방식으로 나열합니다. 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.27.0 — `LIST_DIR`: 따라갈 수 없는 링크, 이름 패턴, 이름만 나열

문법 변경 없음, 내장 함수 하나 추가. 한 사용자가 링크로 가득한 디렉터리를 나열했는데, 링크 하나가
더 이상 존재하지 않는 파일을 가리키고 있었습니다. `LIST_DIR` 호출 전체가 실패했고, 메시지는 그
링크의 경로뿐이었습니다. 링크가 많은 디렉터리는 성공하는 경우에도 느렸는데, type과 size를 읽으려고
링크를 하나하나 따라가기 때문입니다.

- **따라갈 수 없는 링크** — 가리키는 대상이 없거나 접근할 수 없거나, 링크끼리 서로를 가리키는
  경우 — 는 호출을 실패시키지 않고 새 type `"link"`, size `0`으로 나열됩니다. 따라갈 수 있는 링크는
  전처럼 가리키는 파일이나 디렉터리로 나열됩니다. 디렉터리의 `size`는 `0`이고, 디렉터리를 읽는
  도중 삭제된 항목은 빠집니다.
- **`LIST_DIR(path, pattern)`**: 선택 인자인 glob — `*`, `?`, `[...]`, `[!...]`, `{a,b}` — 에 이름이
  맞는 항목만 남깁니다. 비어 있거나, `/`가 들어 있거나, 형식이 잘못된 패턴은 error Result입니다.
- **`LIST_DIR_NAMES(path, [pattern])`**는 항목을 들여다보거나 링크를 따라가지 않고 이름만
  반환하므로, 큰 디렉터리에서 훨씬 빠릅니다.
- `path`가 존재하지 않거나, 디렉터리가 아니거나, 읽을 수 없으면 이유와 경로를 담은 메시지의 error
  Result를 반환합니다(`No such file or directory: /data/in`).

[디렉터리 나열하기](#디렉터리-나열하기) 참고. 그런 링크 때문에 `LIST_DIR`가 실패하는 것이나 그런
링크가 빈 `"file"`로 나열되는 것에 기대던 스크립트만 동작이 바뀝니다. Java 25 런타임이 구현합니다.
JavaScript 런타임에는 파일 시스템이 없습니다. playground는 가상 파일 위에 패턴과 `LIST_DIR_NAMES`를
구현하며, 가상 파일에는 링크가 없습니다. 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.26.0 — `FILE_LINES`: 쓰이는 만큼 읽히는 배열로서의 파일

비파괴 변경: 내장 함수 하나, 문법 변경 없음. 메모리에 담을 수 없을 만큼 큰 파일을 지나가는 방법은
`READ_LINES` 윈도우뿐이었는데, 그 관용구 — 오프셋, 개수, 안쪽 루프, 빈 윈도우 검사 — 는 어색할 뿐
아니라 느립니다(윈도우마다 파일을 처음부터 다시 읽으므로 전체 한 번 지나가는 데 제곱 시간이
듭니다). 새 내장 함수는 평범한 루프를 올바른 도구로 만듭니다:

- **`FILE_LINES(path)`**는 파일의 줄들을 평범한 문자열 배열로 반환합니다 — `TYPE_OF`는
  `"array"`, `LEN`, 인덱싱, `SLICE`, `==`, `JSON_FORMAT`, 루프, 복사 — 다만 런타임은 파일을 *배열이
  쓰일 때* 읽습니다: 루프는 조각 단위로 읽으며 현재 줄만 유지하고, `LEN`은 보관 없이 세고, 복사는
  아무것도 읽지 않습니다. 크기와 상관없이 `loop line in FILE_LINES(path) infinite do`로 파일을
  처리할 수 있습니다. 배열을 통째로 쓰면(요소, 정렬, 출력, 호스트로 반환) 파일 전체를 읽으며,
  호스트의 통째 사용 상한(기본 64 MB)을 넘으면 런타임 에러입니다.
  [파일을 한 줄씩 처리하기](#파일을-한-줄씩-처리하기) 참고.
- 배열은 호출 시점의 파일입니다: 그 뒤에 추가된 줄은 배열의 일부가 아니고, 그 뒤에 잘리거나 다시
  쓰이거나 교체되거나 삭제된 파일은 다음 읽기에서 섞인 내용 대신 `FILE_LINES() cannot read '...':
  it was modified after FILE_LINES() was called — call FILE_LINES() again`으로 실패합니다.
- 다른 파일 내장 함수와 달리 Result를 반환하지 않습니다: 읽을 수 없는 파일은 호출 시점의 런타임
  에러(`FILE_LINES() cannot read '...': no such file`)이고, 잘못된 UTF-8이나 호스트의 줄 길이
  상한(기본 16 MB)을 넘는 줄은 그 줄에 도달했을 때의 런타임 에러입니다. 선행 UTF-8 BOM은
  제거됩니다. 읽기는 다른 파일 내장 함수처럼 호출한 스레드를 중단시킵니다.

`READ_LINES`, `READ_FILE`, `READ_JSON_FILE`은 그대로입니다. Java 25 런타임이 구현합니다.
JavaScript 런타임에는 파일 시스템이 없으므로 호스트가 제공하지 않는 한(playground는 가상 파일
위에 제공합니다) 이 내장 함수는 런타임 에러이며, 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.25.0 — `TO_NUMBER`는 정확히 10진수 표기만 읽음

약한 비호환 변경이며 문법 변경은 없습니다. 이전 `TO_NUMBER`는 "유효한 숫자 문자열이 아니면
에러"라고만 했고, 그 의미는 런타임마다 호스트 플랫폼의 숫자 파서에 맡겨져 있었습니다. 두
런타임은 같은 10진수 표기를 받았지만 그 밖에서는 결과가 달랐습니다. 새 규칙
([숫자 텍스트](#숫자-텍스트))은 두 런타임이 모두 받던 표기는 그대로 두고 나머지를 정리합니다:

- **10진수 표기만.** JavaScript 런타임은 `0x`/`0X` 16진수, `0o` 8진수, `0b` 2진수도
  읽었습니다(`"0x10"` → `16`). Java 25 런타임은 타입 접미사 `f`/`F`/`d`/`D`(`"1f"` → `1`),
  16진 부동소수점(`"0x1p3"` → `8`), `"NaN"`, 정수 텍스트의 ASCII가 아닌 숫자(`"１２"` → `12`)도
  읽었습니다. 이제 모두 런타임 에러입니다.
- **앞뒤 공백은 `TRIM`과 같은 집합.** Java 25 런타임은 나머지 C0 제어 문자(U+0000–U+0008,
  U+000E–U+001F)도 무시했고, JavaScript 런타임은 no-break space U+00A0, 나머지 유니코드 공백과
  구분자, BOM U+FEFF도 무시했습니다. 이제는 [공백](#공백) 6개 문자만 무시하므로 다른 문자는
  먼저(예: `REPLACE`로) 제거해야 합니다.
- **무한대 없음.** 두 런타임 모두 `"Infinity"`, `"-Infinity"`, 표현할 수 없을 만큼 큰
  표기(`"1e999"`)를 무한대로 바꿨고, `JSON_FORMAT`은 이 값을 Java 25에서는 JSON으로 올바르지
  않은 토큰 `Infinity`로, JavaScript에서는 `null`로 썼습니다(v0.32.0부터는
  [에러](#v0320--json에는-infinity와-nan이-없음)). 이제 `"Infinity"`는 다른 비숫자
  텍스트처럼 실패하고, 표현할 수 없을 만큼 큰 표기는 `TO_NUMBER() value out of range: '1e999'`로
  실패합니다. 두 런타임이 공유하던 동작이 바뀌는 것은 이 항목뿐입니다.
- **메시지 하나.** 변환되지 않는 텍스트는 받은 인자를 그대로 넣어
  `TO_NUMBER() cannot convert 'x' to number`를 보고합니다. Java 25의
  `Cannot convert 'x' to number`와 JavaScript의 `TO_NUMBER() cannot convert empty string`을
  대체합니다.

현행 Java 25 및 JavaScript 런타임이 구현하며 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.24.0 — `WORDS`, 공백 문자 집합 고정, 빈 `SPLIT` 구분자 금지

약한 비호환 변경이며 문법 변경은 없습니다. 단어 `["test", "1", "2"]`를 기대한 곳에서
`SPLIT("    test 1  2", " ")`이 `["", "", "", "", "test", "1", "", "2"]`를 반환한 일을 계기로 한
문자열 함수 관련 세 항목입니다:

- **`WORDS(s)`**(추가)는 연속된 공백을 기준으로 나누고 앞뒤 공백은 무시하므로 빈 문자열을
  만들지 않습니다: `WORDS("    test 1  2")` → `["test", "1", "2"]`, 빈 입력이나 공백뿐인 입력 →
  `[]`. `SPLIT`은 무손실 계약을 그대로 유지합니다 — 빈 필드를 모두 남기므로
  `JOIN(SPLIT(s, d), d) == s`가 성립하고 CSV류의 빈 필드도 보존됩니다. 대신 그 계약을 표에
  명시했습니다(이전 문구는 후행 빈 문자열만 언급). 인자 하나짜리 `SPLIT(s)`는 채택하지
  않았습니다. 인자 개수에 따라 빈 필드 처리 방식이 달라지는 규칙이 되어, v0.7.0에서
  `RANDOM`에서 없앤 것과 같은 종류의 함정이기 때문입니다.
- **공백 문자 집합 고정**: `TRIM`과 `WORDS`의 공백을 스페이스, `\t`, `\n`, 수직 탭 U+000B,
  폼 피드 U+000C, `\r`의 ASCII 문자 6개로 정합니다. 이전 `TRIM`은 "공백"이라고만 했고, 이
  6개 밖에서는 런타임마다 동작이 달랐습니다. Java 25 런타임은 나머지 C0 제어 문자
  (U+0000–U+0008, U+000E–U+001F)도 제거했고, JavaScript 런타임은 no-break space U+00A0,
  유니코드 공백 U+1680, U+2000–U+200A, U+202F, U+205F, U+3000, 구분자 U+2028/U+2029, BOM U+FEFF도
  제거했습니다. 6개는 두 런타임이 이미 공통으로 제거하던 문자 그대로이므로 달라지는 것은 서로
  어긋나던 부분뿐입니다. 추가 제거에 기대던 스크립트는 `TRIM` 전에 해당 문자를 직접(예:
  `REPLACE`로) 제거해야 합니다.
- **빈 `SPLIT` 구분자는 런타임 에러** (`SPLIT() requires a non-empty delimiter`)입니다. `FIND`의
  빈 검색 문자열(v0.17.0)과 같은 처리입니다. 이전에는 정의되지 않았고 런타임마다 결과가
  달랐습니다 — `SPLIT("abc", "")`은 Java 25에서 `["a", "b", "c", ""]`, JavaScript에서
  `["a", "b", "c"]`였고, `SPLIT("", "")`은 `[""]`와 `[]`였습니다. 문자 단위 분리는 `CHARS(s)`를
  사용하세요.

현행 Java 25 및 JavaScript 런타임이 구현하며 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.23.0 — import와 함수 전용 모듈

최상위 `import module.path[.N] as alias`와 `alias::function(...)` 호출을 추가합니다. Import된
소스는 root-level 함수만 공개하고 top-level 코드는 실행하지 않으며, 전역은 격리되고 중첩
import는 Entry 실행 전에 거부됩니다. 모듈 경계에서 인자와 반환값을 deep copy하고, `multi`는
기존 worker/monitor purity 모델 아래 module 전역도 함께 snapshot합니다. Module/version 해석은
호스트가 담당합니다. 현행 Java 25 및 JavaScript 런타임이 구현하며 동결된 Java 7/8 런타임은
구현하지 않습니다.

문법 수준에서 약한 비호환 변경입니다. `import`와 `as`가 예약어가 되므로 변수, 함수, parameter 등
식별자로 사용한 script는 이름을 바꿔야 합니다. v0.9.0의 `elseif`, v0.19.0의 `limit`와 같은
호환성 등급입니다.

### v0.22.0 — 워커 스레드 디버깅, monitor 제외

추가적 변경이며 문법과 일반 실행 동작은 바뀌지 않습니다. 호스트 디버그 모드에서 `debug` 문과
라인 브레이크포인트가 main 논리 스레드와 모든 `multi` 워커에 적용됩니다. 중단은 논리 스레드를
식별하고 해당 워커의 지역 변수, 전역 스냅샷, 콜스택을 노출합니다. step은 이를 설정한 워커에
묶이고, 명시적 중단은 다른 워커에서도 발생할 수 있습니다. Monitor iteration은 중단되지 않으며
본문의 `debug` 문은 계속 no-op입니다. 현행 Java 25 및 JavaScript 런타임이 이 동작을 구현하고,
동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.21.0 — monitor 스레드 정보와 SHELL 1라인 진행 출력

monitor 안에서 스레드 Result의 `value`를 읽는 코드에 한해 약한 비호환 변경이며, 문법과
`multi` 종료 뒤의 결과는 바뀌지 않습니다. 각 monitor 캡쳐는 복사된 Result의 value를
`{id, key, functionName, state, returnValue, shell}`로 투영합니다. 실제 워커 값은
`returnValue`에 있고 live/최종 컬렉션은 변경하지 않습니다. `shell`은 워커의 현재 또는 가장
최근 SHELL 호출 하나만 유지합니다. `output`은 앞선 캡쳐 이후 출력이 갱신됐을 때만 최신 1라인
tail이고(`updated=true`), 아니면 `""`입니다. 별도 `tail` 절은 추가하지 않았습니다. 호스트가
제공하지 못하는 프로세스 필드는 `{}`입니다. 제한된 SHELL 캡쳐는 상한을 넘으면 최신 suffix를
유지하므로 과거 출력은 누락될 수 있습니다. 현행 Java 25 및 JavaScript 런타임이 이 스펙을
구현하며, 동결된 Java 7/8 런타임은 구현하지 않습니다.

### v0.20.0 — `_ARGS`: 위치 기반 호출 인자

추가적, 비호환 없음(문법 무변경; `_ARGS`가 `_PROPS`에 이어 두 번째 예약 전역이 됨). 호출의
위치 인자 — 레퍼런스 CLI에서는 스크립트 경로 뒤의 모든 것 — 를 문자열 배열 `_ARGS`로
노출합니다: 1-based, 순회 가능, 항상 존재(없으면 빈 배열). 인자는 의도적으로 `_PROPS` 밖에
둡니다(문서화된 순회·덤프 패턴 보존), 호출자가 `_ARGS`라는 프로퍼티를 주입하면 그 값이
이깁니다(`_PROPS`와 동일 우선순위 규칙). 원소는 문자열이고 숫자 변환은 명시적(`TO_NUMBER`) —
명목적 숫자 정체성(v0.14.0)과 일관됩니다.

### v0.19.0 — `multi ... limit K`: multi 블록 동시성 상한

거의 비호환 없음(`limit`이 예약어가 됨 — 식별자로 쓰던 스크립트는 이름 변경 필요, v0.9.0의
`elseif`와 같은 부류). 설계 아크는 `docs/design-draft-multi-limit.md`.

`multi`의 선택적 `limit K` 절이 동시에 실행되는 스레드 수를 제한합니다: 처음 `K`개가 spawn
시점에 시작하고, 스레드가 끝날 때마다 **spawn 순서로** 다음을 결정론적으로 투입합니다. 이로써
잡당 스레드 하나라는 자연스러운 워커 풀이 안전하고 자기-균형적이 됩니다 — 이전에는 잡 N개를
스레드 K개로 돌리는 유일한 방법이 수동 스트라이핑 관용구(스트라이드 산술, 동적 인덱싱, 워커별
슬라이스 함수)였고, 부하 재분배도 동시 `SHELL`/`HTTP` 연산의 상한도 불가능했습니다.

- limit 표현식은 `multi` 진입 시 한 번 평가(텍스트 순서: 전역 스냅샷·설정보다 먼저); 양의
  정수 필수 — 0/음수/소수/비숫자는 런타임 에러이며, 명목적 정체성(v0.14.0)에 따라
  `limit 2.0`도 에러.
- 설정 단계 불변: 인자는 여전히 `thread` 문 시점에 캡처되고 `"running"` 항목이 선등록됨.
  본문 시작만 지연; 대기 스레드는 `"running"`으로 읽힘 — 새 Result status 없음.
- `K >=` spawn 수 ≡ limit 없음; `limit 1` = spawn 순서 순차 실행.
- monitor 감시 쓰레드는 슬롯을 소비하지 않음.

### v0.18.0 — 파일 전체 및 JSON 파일 I/O: READ_FILE, READ_JSON_FILE, WRITE_JSON_FILE

추가적, 비파괴. 파일 I/O 그룹의 대칭을 완성하는 내장 함수 셋 — 모두 그룹의 나머지와 같이
호스트 게이트 대상이며 Result를 반환합니다:

- `READ_FILE(path)` — `WRITE_FILE`에 없던 대응 함수: 파일 전체를 하나의 문자열로(UTF-8, 내용
  그대로). 내용이면 `ok`, 읽기 실패면 `error`. 큰 파일에는 윈도우 방식 `READ_LINES`가 여전히
  적합합니다.
- `READ_JSON_FILE(path)` — 읽기+JSON 파싱 원콜. 파싱된 값 — `JSON_PARSE`와 동일한 변환(객체·
  배열·스칼라·일급 `null`) — 이면 `ok`, 파일을 읽을 수 없거나 유효한 JSON이 아니면 `error`
  (메시지는 읽기 실패 또는 파서의 것). RFC 8259가 허용하는 대로 선행 UTF-8 BOM은 무시합니다.
  파일 개행을 조용히 정규화하고 Result 대신 무관한 위치 지정 에러로 실패하던 3단계
  `JSON_PARSE(JOIN(UNWRAP(READ_LINES(path)), "\n"))` 관용구를 대체합니다.
- `WRITE_JSON_FILE(path, value)` — `READ_JSON_FILE`의 대응 함수: `value`를 `JSON_FORMAT`과
  정확히 같게 직렬화해 뒤에 줄바꿈 하나를 붙여 파일에 씁니다(덮어쓰기; POSIX 텍스트 파일).
  `WRITE_JSON_FILE` → `READ_JSON_FILE` 왕복은 일급 `null`을 포함해 무손실입니다. 끝 줄바꿈
  없는 byte-exact 출력이 필요하면 `WRITE_FILE(path, JSON_FORMAT(value))`를 쓰면 됩니다.

### v0.17.0 — 리터럴 위치 검색: FIND, FIND_FIRST, FIND_LAST

추가적, 비파괴. **1-기반 위치**를 알려주는 리터럴(정규식 아님) 문자열 검색 내장 함수 셋:
`FIND(s, sub)`는 `s`에서 `sub`가 시작하는 *모든* 위치의 배열을 오름차순으로 반환하며,
**겹치는 발생도 포함**합니다 — `FIND("aaa", "aa")` → `[1, 2]`; 발생이 없으면 `[]`.
`FIND_FIRST(s, sub)` / `FIND_LAST(s, sub)`는 첫 / 마지막 위치를 반환하고, 없으면 `0`입니다
(1-기반 인덱싱에서 `0`은 유효한 위치가 될 수 없으므로 `if FIND_FIRST(s, sub) > 0`이 존재 여부
관용구입니다 — 또는 그냥 `CONTAINS`를 쓰면 됩니다). 겹침을 세는 것이 세 함수의 상호 일관성을
지킵니다: `FIND_FIRST`/`FIND_LAST`는 정의상 `FIND`의 첫/마지막 요소이고, `FIND_LAST`는 통상적인
`lastIndexOf`(겹침 스캔)와 일치합니다. 두 인자 모두 문자열이어야 하며, 검색 문자열은
**비어 있으면 안 됩니다** — 빈 `sub`는 런타임 에러입니다(모든 경계가 "일치"하므로 쓸모 있는
위치 목록이 존재하지 않습니다).

### v0.16.0 — monitor는 감시(watchdog) 쓰레드

`monitor` 절이 이름 그대로의 것으로 재명세됩니다: 런타임이 워커들과 나란히 자동으로 생성·관리하는
**감시 쓰레드**입니다([Monitor 절](#monitor-절) 참고). `monitor 500`은 감시 쓰레드가 **iteration
사이에 500ms씩 sleep**한다는 뜻이며(루프 안에서 `SLEEP`을 도는 쓰레드처럼 fixed-delay) — "500ms마다
폴링"이 아닙니다. 감시 쓰레드는 워커 쓰레드와 같은 순수성 규칙을 따르고, 다른 쓰레드들을 **캡쳐
스냅샷**으로 관찰합니다:

- **iteration 스코프**: 각 iteration은 함수 호출처럼 새 지역 스코프에서 실행됩니다 — 본문에서 지역
  할당, 루프, 함수 호출이 이제 허용됩니다(이전에는 *모든* 할당이 런타임 에러). 지역 변수는
  iteration 간에 이월되지 않습니다.
- **워커 순수성**: `::` 전역 쓰기는 워커와 동일한 에러를 냅니다(`Cannot assign to global variable
  '::x' inside multi block. ...`); 전용 "읽기 전용 monitor" 에러는 사라졌습니다. 전역은 `::`로만
  읽을 수 있습니다 — monitor가 접두사 없는 이름으로 전역을 읽을 수 있던 문서화되지 않은
  fallthrough는 제거됩니다(접두사 없는 이름은 함수 안에서와 똑같이 지역입니다).
- **라이브 뷰가 아닌 캡쳐**: 결과 컬렉션 변수는 이제 iteration 시작 시점에 찍은 깊은 복사 스냅샷을
  담으므로, 본문이 중단되더라도 iteration 전체에서 읽기가 일관됩니다; 다음 iteration이 새로
  캡쳐합니다. (중단하는 본문에서만 관측 가능 — iteration별 값은 동일합니다.)
- **불변**: sleep-우선 케이던스, 모든 워커 완료 후 보장되는 최종 iteration, `[MONITOR ERROR]` 보고
  (실패한 iteration은 중간 iteration을 중단시키고, 최종 iteration은 여전히 실행), 설정-지역 불가시
  규칙.

재명세와 함께 이 배치는 **스냅샷 시점도 확정**합니다: 스냅샷은 `multi` 진입 시, 설정 단계 실행
전에 찍힙니다([의미론](#의미론) 참고). 스펙은 원래 "multi 진입 시"라고 명시했고 v1/js는 그렇게
동작했지만, 레퍼런스 런타임이 조용히 설정-후 스냅샷으로 표류해 설정 단계의 `::` 쓰기가 워커에
보였습니다. 레퍼런스를 진입-시점으로 복원; 픽스처 121이 고정합니다.

**마일드하게 breaking**: 그 *에러에 의존*하던 스크립트(현실적으로 없음)나 monitor 안에서 접두사
없이 전역을 읽던 스크립트는 `::`로 바꿔야 합니다. 그 외는 전부 엄격히 더 허용적입니다.
마이그레이션: 예상 없음. 픽스처 32가 전역-쓰기 에러를 다시 고정; 117은 본문의 iteration
지역변수·루프·함수 호출과 캡쳐 읽기를, 118은 중단 하의 캡쳐-대-라이브를, 119는 중첩 `::g.x`
멤버-쓰기 가드(에러·위치·불변 전역)를, 120은 fresh-scope 판별(중간 iteration의 지역변수는 최종
iteration에서 미정의)을, 121은 진입-시점 스냅샷을 고정합니다.

### v0.15.0 — CONTAINS의 배열 멤버십 검사

추가적, 비파괴. `CONTAINS`가 이제 첫 인자로 **배열**도 받아, 둘째 인자가 그 요소이면 `true`를
반환합니다 — `CONTAINS([1, 2, 3], 2)` → `true`. 멤버십은 `==`를 사용하므로 값 기반이고
객체/배열은 깊은 비교이며 타입이 다르면 엄격히 불일치합니다. 기존 문자열-부분검색 형태는 그대로이고,
빌트인은 첫 인자의 타입으로 디스패치합니다.

### v0.14.0 — 숫자 모델과 로드 시점 거부 확정 (마지막 v1.0 게이트 항목)

v1.0 준비 검토의 마지막 열린 코너를 닫습니다(`docs/design-draft-v1.0-gate.md` 항목 4 + 항목 2의
개정). **픽스처가 커버하는 어떤 스크립트도 닿지 않는 코너에서만 breaking.**

- **정수·소수 구분은 명목적(출처 기반)**: 숫자의 종류는 값이 정합인지가 아니라 생산 지점에서
  고정됩니다. `2.0 * 1500000000`은 소수 `3000000000`(오버플로 없음)이고, `2 * 1500000000`(둘 다
  정수)은 오버플로합니다; `.`/`e`/`E`가 있는 토큰의 `JSON_PARSE`/`TO_NUMBER`는 정합이어도
  소수입니다(`"2.0"`, `"2e0"`). 이전에는 v1이 정합 결과를 정수로 재박싱(오버플로마저 조용히
  승격)했고 js는 오버플로가 데이터 의존적이었습니다; 이제 둘 다 레퍼런스와 일치합니다. 정수에 대한
  `SUM`도 오버플로 규칙에 합류합니다.
- **표시는 ECMA-262 `Number::toString`** — `PRINT`/`TO_STRING`/`JSON_FORMAT` 공통: 최단 round-trip
  자릿수, `[1e-6, 1e21)` 범위는 평문, 밖은 지수형(`1e+21`, `1e-7`). 일상 대역(`0.0001`, epoch-ms
  타임스탬프, `6000000000`)이 과학적 표기 누출 없이 평문으로 렌더링됩니다.
- **차단 구문은 로드 시점에 거부**(v0.13.0 항목 2 개정): 숨김 키워드나 무시된 함수를 어디에서든 —
  죽은 분기와 `thread` spawn 포함 — 이름으로 언급하는 스크립트는 아예 실행되지 않습니다; 첫 문장
  전에, 문서 순서상 첫 위반으로 거부됩니다. 호출별 런타임 에러와 v0.13.0 워커-격리 동작을 하나의
  규칙으로 대체합니다: 어디에든 존재하면 그 스크립트는 이 환경에서 무효입니다.

### v0.13.0 — 경계 확정: 정수 범위, spawn 격리, 디스패치 이름

v1.0 준비 리뷰(`docs/design-draft-v1.0-gate.md`)에서 자람: 픽스처 스위트가 덮지 않던 구석을 찔러
보니 세 런타임이 3갈래로 갈렸고, 이제 명세합니다. **그 구석에서만 파괴적** — 픽스처가 덮는 동작은
변하지 않습니다.

- **정수 범위 확정**: 32비트 부호 있는 정수([v0.33.0](#v0330--정수는-9007199254740991까지)에서
  ±(2⁵³ − 1)로 확대). 범위를 벗어나는 정수 리터럴과 오버플로하는 정수
  산술(`+`, `-`, `*`, 단항 `-`, 그리고 정수를 만드는 `FLOOR`/`CEIL`/`ROUND`/`ABS`)은 런타임
  에러입니다(`Integer literal out of range: …` / `Integer overflow`) — 이전에는 레퍼런스가 조용히
  랩(또는 클램프)하고, v1은 지수 표기 소수로 승격하고, js는 범위 밖 정수를 만들었습니다. 데이터
  변환(`JSON_PARSE`/`TO_NUMBER`)은 계속 소수로 승격합니다 — JSON 왕복은 그대로입니다.
- **`thread` spawn의 차단 함수는 워커 격리**: 숨긴/무시된 함수가 spawn을 통해 호출되면 그 워커만
  실패합니다(`[THREAD ERROR]` + 에러 Result) — 다른 모든 워커 에러와 일관됩니다. 이전에는 v1/js가
  spawn 처리 중 전체 런을 실패시켰습니다.
- **인터프리터 디스패치 이름은 호스트 경계에서도 완전 예약**: `PRINT`, `SLEEP`, `FAIL`, `UNWRAP`
  이름의 외부 함수 등록은 이제 호스트 API 에러입니다(이전: `PRINT`/`SLEEP`은 구현 정의,
  `FAIL`/`UNWRAP`은 조용히 무시).
- 비규범: 자원 한계(재귀 깊이, 메모리)를 호스트 재량으로 명시 문서화; 루프 반복 상한은 기존
  명세 그대로입니다.

### v0.12.0 — 전부-대문자 함수 네임스페이스 예약

스크립트는 더 이상 이름이 전부 대문자인(`^[A-Z][A-Z0-9_]*$`) 함수를 정의할 수 없습니다 — 정의 자체가 정의 위치에서의 런타임 에러입니다 ([예약된 함수 이름](#예약된-함수-이름) 참고). 명명 관례가 보장이 됩니다: ALL-CAPS 호출은 키워드가 언제나 언어의 것이듯 언제나 빌트인 또는 호스트 제공 함수입니다 — 그러면서도 함수로 남습니다(합성 가능, 호스트의 ignored-functions로 차단 가능). 빌트인에 관한 한 v0.11.0 shadowing 규칙의 실질적 필요를 대체합니다: 스크립트 함수와 빌트인의 충돌이 더 이상 존재할 수 없으므로, 미래의 빌트인 추가는 구조적으로 비파괴입니다. 분석: `docs/design-draft-reserved-uppercase-namespace.md` (논의의 발단이었던 `sleep` 키워드 제안의 기각 사유와, [블로킹과 중단](#블로킹과-중단)으로 문서화된 중단 모델도 기록).

**마이그레이션 노트 (breaking):** 스크립트가 정의한 전부-대문자 함수는 이름을 바꾸세요 — 에러가 정의 라인을 지목합니다. 채택 시점의 코퍼스 조사에서 컨포먼스 스위트 밖에는 그런 정의가 없었습니다. shadow-mocking 패턴(`function SLEEP(...)`으로 빌트인 대체)은 더 이상 불가능합니다 — 호스트 외부 함수 주입 또는 소문자 래퍼를 쓰세요. 변수 이름은 영향받지 않습니다.

### v0.11.0 — 함수 이름 해석 확정

함수 호출이 이제 명세된 순서로 해석됩니다 — 호스트 차단 검사 → 스크립트 정의 함수 → 빌트인/외부 함수 ([이름 해석](#이름-해석) 참고) — 즉 모든 런타임에서 스크립트가 정의한 함수가 같은 이름의 빌트인·외부 함수를 가립니다. 이전에는 구현 정의였습니다: 레퍼런스 런타임은 원래 스크립트 함수를 먼저 해석했지만, v1/js 런타임은 빌트인을 먼저 해석했습니다(그곳에선 스크립트 자신의 `OK`, `LEN` 등이 조용히 빌트인으로 해석됨). 스크립트-함수-우선 확정으로 향후 빌트인 추가가 진정한 비파괴가 됩니다.

**마이그레이션 노트 (v1/js 런타임만):** 빌트인 이름으로 함수를 정의하고 *빌트인이 이기는 것에 의존하던* 스크립트는 그 함수의 이름을 바꿔야 합니다. 문법·키워드 변경 없음; 기존 픽스처는 byte 동일.

### v0.10.0 — Result 승격 (`FAIL`/`UNWRAP`)과 genuine Result

새 빌트인 5종 — `FAIL`, `UNWRAP`, `OK`, `ERR`, `IS_RESULT` — 과 *genuine Result* 출처 규칙 ([Genuine Result와 `FAIL`, `UNWRAP`](#genuine-result와-fail-unwrap) 참고). Result 패턴은 복구 가능한 에러를 다룹니다; 이 배치는 빠져 있던 **승격** 방향을 추가합니다: 스크립트가 이제 에러를 치명적이라고 선언할 수 있고(`FAIL`), `UNWRAP`은 검사-후-승격 체인을 호출 하나로 압축합니다. `OK`/`ERR`는 genuine Result를 생성하며(구조화된 결과 반환과 Result 반환 호출의 mock 작성용), `IS_RESULT`는 출처를 관찰합니다.

**비파괴**: 문법·키워드 변경 없음; 기존 동작 변경 없음; 기존 픽스처는 byte 동일. `OK`/`ERR`/`IS_RESULT` 이름으로 외부 함수를 등록해 둔 호스트는 기존 동작을 유지합니다(등록이 새 빌트인을 가림); 반면 외부 등록된 `FAIL`/`UNWRAP`은 빌트인에 가려집니다 — `PRINT`/`SLEEP`처럼 인터프리터가 직접 디스패치하기 때문입니다. *스크립트가 정의한* 함수가 빌트인 이름을 가리는지는 구현 정의입니다(스크립트 함수와 빌트인 중 무엇이 이기는지 런타임마다 다름) — 자체 `OK`/`ERR`/`IS_RESULT` 함수를 정의한 스크립트는 이름을 바꾸세요. `UNWRAP`은 genuine Result만 받습니다 — `UNWRAP`과 상호작용해야 하는 수제 `{"status": ..., "ok": ..., "value": ...}` 리터럴은 `OK(v)`/`ERR(v)`로 교체하세요.

### v0.9.0 — `elseif`

Lua 스타일 `elseif`([#3](https://github.com/flatide/ProperTee/issues/3)): 다분기가 더 이상 `else if ... end` 중첩으로 `end`를 쌓지 않습니다 — 체인 하나에 `end` 하나. 조건은 위에서 아래로 검사되고, 처음 `true`가 된 가지가 이기며 이후 조건은 평가되지 않습니다(따라서 타입 검사도 없음). 평가되는 각 조건에는 엄격 불리언 규칙(spec v0.7.0)이 적용되고, `if` 키워드를 숨기면 체인 전체가 막힙니다.

**마이그레이션 노트:** `elseif`는 이제 예약어입니다 — 변수·함수 이름으로 쓰던 스크립트는 이름을 바꿔야 합니다. 기존의 중첩 `else if ... end` 체인은 그대로 동작합니다.

### v0.8.0 — 일급 `null`

`null`이 일곱 번째 값 타입이 되었습니다([#4](https://github.com/flatide/ProperTee/issues/4)). JSON 무손실 왕복을 위한 것입니다 — JSON은 ProperTee의 중심이고 `null`은 표준이자 의미 있는 JSON 값인데, 이전에는 표현할 수 없었습니다(`JSON_PARSE`가 `{}`로 뭉갰고, `JSON_FORMAT`은 `null`을 낼 방법이 없었습니다).

설계 원칙은 **암묵적 null 금지(no implicit null)** 입니다: 언어 자체는 절대 `null`을 만들지 않으므로(생략 인자·bare `return`은 여전히 `{}`), 변수가 뜻하지 않게 nullable이 되지 않습니다 — `null`은 `null` 리터럴 또는 데이터(`JSON_PARSE`, 호스트 주입 값)로만 유입됩니다. 유입된 뒤에는 불활성 데이터입니다: 동등 비교와 `TYPE_OF`(→ `"null"`)는 동작하고, 조건·논리·산술·멤버 접근은 런타임 에러입니다(spec v0.7.0의 엄격성이 그대로 적용). null 전파는 없습니다.

**마이그레이션 노트:**

- **`null`은 이제 예약어입니다.** `null`을 변수·함수 이름으로 쓰던 스크립트는 이름을 바꿔야 합니다(이전에는 일반 식별자로 파싱).
- **`JSON_PARSE`가 JSON `null`을 더 이상 `{}`로 정규화하지 않습니다.** 파싱된 필드를 `== {}`로 비교해 JSON `null`을 감지하던 코드는 `== null` 비교로 바꿔야 합니다. JSON에 실제로 `{}`인 필드는 영향이 없습니다.

### v0.7.0 — breaking 변경 배치

다섯 개의 breaking 변경([#1](https://github.com/flatide/ProperTee/issues/1), [#2](https://github.com/flatide/ProperTee/issues/2), [#5](https://github.com/flatide/ProperTee/issues/5), [#6](https://github.com/flatide/ProperTee/issues/6), [#7](https://github.com/flatide/ProperTee/issues/7))을 한 번에 묶어 스크립트 이관이 1회로 끝나도록 했습니다. **마이그레이션 노트:**

- **조건 엄격화** (#1): 비불리언 `if`/`loop` 조건은 이제 런타임 에러(`Condition requires a boolean value`)입니다. 이전에는 조용히 거짓 취급 — `if LEN(arr) then`은 절대 실행되지 않았지만 이제 시끄럽게 실패합니다. 명시적 비교를 쓰세요(`if LEN(arr) > 0 then`).
- **`and`/`or` 단축 평가** (#2): 좌→우로 평가하며 결과가 결정되는 즉시 중단합니다 — `false and X` / `true or X`는 `X`를 부수효과 포함 평가하지 않습니다. `if HAS_KEY(obj, "k") and obj.k == 1 then` 가드가 가능해집니다. 피연산자 타입 에러는 이제 실제 평가된 피연산자의 타입만 보고합니다(`Got number and number`가 아니라 `Got number`).
- **`RANDOM(max)` 제거** (#5): 단일 인자 형태(0 ~ max−1, 배타)는 포함 규약인 2-인자 형태와 충돌했습니다. 단일 인자 호출은 런타임 에러이며, 기존 의미는 `RANDOM(0, max - 1)`로 대체하세요.
- **`SLICE(arr, start, count)`** (#6): 제3인자가 이제 **count**이며 `SUBSTRING`·`READ_LINES`와 통일됩니다. 기존 제3인자는 실질적으로 1-기반 *포함* end였으므로(이전 스펙의 "end는 배타적"은 0-기반 내부 경계 서술) `SLICE(a, s, e)` → `SLICE(a, s, e - s + 1)`로 이관하세요.
- **`LEN` 엄격화** (#7): 숫자·불리언에 `LEN`은 조용한 `0` 반환 대신 런타임 에러(`LEN() requires a string, array, or object argument`)입니다.

### v0.6.0

- **HTTP 내장 함수**: `HTTP_GET(url, [options])`, `HTTP_POST(url, body, [options])`, 범용 `HTTP(method, url, [options])`. 호스트 제공 기능(`PlatformProvider`). `value`가 `{status, body, headers}`인 Result 반환; `ok`는 2xx일 때만 true, 전송 실패 시 `{status: 0, body: <메시지>, headers: {}}`.

### v0.5.0

- **`_PROPS` 예약 객체**: 호스트가 주입한 모든 프로퍼티를 하나의 객체 `_PROPS` 로도 접근할 수 있습니다(예: `PRINT(_PROPS)`, `JSON_FORMAT(_PROPS)`, `KEYS(_PROPS)`, `_PROPS.a`). 개별 키는 그대로 직접 접근 가능하며, 입력 전체를 덤프·순회·전달할 수 있습니다. 함수/`multi` 설정 내부에서는 `::_PROPS` 사용. 입력에 `_PROPS` 키가 있으면 그 값을 그대로 사용합니다.

### v0.4.0

- **파일 I/O 내장 함수**: `FILE_EXISTS()`, `FILE_INFO()`, `READ_LINES()`, `WRITE_FILE()`, `WRITE_LINES()`, `APPEND_FILE()`, `MKDIR()`, `LIST_DIR()`, `DELETE_FILE()`. `READ_LINES`는 1-based offset과 count 제한으로 전체 파일을 메모리에 로드하지 않음. 모든 I/O 함수는 Result 패턴 사용.
- **문자열 매칭 내장 함수**: `CONTAINS()`, `STARTS_WITH()`, `ENDS_WITH()` 단순 검사. `MATCHES()`와 `REGEX_FIND()` 정규식. `REPLACE()` 문자열 치환.
- **객체 확장**: `VALUES()`, `ENTRIES()`, `MERGE()`, `REMOVE_KEY()`.
- **JSON 내장 함수**: `JSON_PARSE()`는 JSON 문자열을 ProperTee 값으로 변환 (JSON `null` → `{}`). `JSON_FORMAT()`은 값을 JSON 문자열로 변환.
- **환경 변수**: `ENV(name, [default])`로 환경 변수 읽기. 미설정 시 `{}` 반환.
- **타입 조회**: `TYPE_OF()`는 타입 이름을 문자열로 반환.
- **문자열 이스케이프 처리**: 문자열 리터럴이 모든 컨텍스트(식, 객체 키, 프로퍼티 접근)에서 이스케이프 시퀀스(`\"`, `\\`, `\n`, `\t`, `\r`)를 처리.
- **PlatformProvider**: ENV와 파일 I/O는 호스트가 제공하는 `PlatformProvider`를 통해 동작. 미제공 시 unsupported 에러 반환.
- **스크립트 확장자**: `.pt` → `.tee`로 변경.

### v0.3.0

- **호스트 환경 제한**: `setHiddenKeywords()`로 언어 키워드를 숨기고 (`if`, `loop`, `function`, `multi`, `thread`, `debug`), `setIgnoredFunctions()`로 내장/외부 함수 호출을 차단합니다. 사용 시 런타임 에러 발생.
- **`SHELL()`과 `SHELL_CTX()` 내장 함수**: 스크립트에서 셸 명령을 실행합니다. `SHELL(cmd)`로 단일 명령, `SHELL(ctx, cmd)`로 `SHELL_CTX(cwd[, env])`에서 받은 컨텍스트로 작업 디렉토리와 환경 변수를 제어. 비동기 실행 — multi 블록에서 셸 명령이 실행되는 동안 다른 스레드는 계속 실행됩니다.
- **일반 식별자 키 금지**: 객체 키는 따옴표 문자열 또는 정수여야 합니다. `{"name": "Alice"}`는 유효하며, `{name: "Alice"}`는 파싱 에러입니다.
- **`debug` 문**: 플레이그라운드 디버거의 명시적 중단점을 위한 새 키워드. 일반 실행에서는 아무 동작 없음(no-op).
- **깊은 복사 값 의미론**: 모든 할당 (변수, 프로퍼티, 함수 인자, 스레드 인자, 루프 변수)이 독립적인 깊은 복사를 생성합니다. 변수 간 공유 가변 상태 없음.
- **범위 문법 `..`**: 범위 배열 문법이 `[start~end]`에서 `[start..end]` 및 `[start..end, step]`으로 변경.
- **정렬 함수**: `SORT()`, `SORT_DESC()`, `SORT_BY()`, `SORT_BY_DESC()`, `REVERSE()` 내장 함수 추가.
- **객체 위치 접근 제거**: 객체의 정수 키는 항상 문자열 키로 해석. `obj.1`은 삽입 순서의 첫 번째 항목이 아닌 키 `"1"`을 읽음.
- **`KEYS()` 내장 함수**: `KEYS(obj)`는 객체의 키를 삽입 순서대로 배열로 반환.

### v0.2.0

- **`RANDOM()`, `MILTIME()`, `DATE()`, `TIME()` 내장 함수**: 랜덤 숫자, 에포크 밀리초, 형식화된 날짜 및 시간 문자열.
- **범위 배열 리터럴**: `[1..5]`는 `[1, 2, 3, 4, 5]`를 생성. 선택적 step: `[1..10, 2]`.
- **`$::var` 문법**: 동적 키와 프로퍼티 접근에서 전역 변수 접근. `obj.$::var` 및 `thread $::var: func()`.
- **Multi 블록 설정 스코프 격리**: 설정 단계가 격리된 스코프에서 실행. 전역 접근에 `::` 필요.
- **빈 동적 키를 이름 없음으로 처리**: 빈 `$var`/`$(expr)` 키는 이름 없는 스레드로 처리 (`"#1"`, `"#2"` 등으로 자동 키 부여).
- **스레드 생성 키 문법**: `thread key: func()` 접두사 문법. 키는 `access` 규칙을 재사용.
- **자동 키 `#` 접두사**: 이름 없는 스레드 결과가 `"1"`, `"2"` 대신 `"#1"`, `"#2"`로 키 부여.
- **동적 스레드 키**: 스레드 생성에서 계산된 키를 위한 `$var` 및 `$(expr)` 문법.
- **스레드 status 필드**: Result 객체의 `status` 필드 (`"running"`, `"done"`, `"error"`).
- **Multi 블록 결과 수집**: `multi resultVar do ... end`로 모든 스레드 결과를 수집.
- **`HAS_KEY()` 내장 함수**: `HAS_KEY(obj, key)`는 `true`/`false`를 반환.
- **`thread` 키워드로 생성**: `thread`를 multi 블록 내 생성 키워드로 재사용.
- **`::` 전역 접두사**: 함수 내부에서 `::x`로 전역 접근. 스레드 순수성 적용.
- **참/거짓 판별**: `true`만 참(truthy).
- **암묵적 반환**: `return` 없는 함수는 `{}`를 반환.

### v0.1.0

- 변수, 함수, 루프, 조건문, 배열, 객체, 문자열, 협력적 멀티스레딩, 30개 내장 함수로 초기 릴리스.
