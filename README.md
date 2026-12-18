# 파이썬 기초 문법 노트북

파이썬을 처음 배우는 사람을 위한 기초 문법 실습 노트북 12개입니다.
`print()`부터 `import`까지 번호 순서대로 따라 하면 됩니다.

## 차례

| 번호 | 노트북 | 배우는 것 | Colab |
|---|---|---|---|
| 1 | [print](1_print.ipynb) | `print()`로 글자 출력하기 — 작은따옴표·큰따옴표, 여러 값, 여러 줄, `format()`, f-string | [열기](https://colab.research.google.com/github/tigerjk9/python-basic-grammer/blob/master/1_print.ipynb) |
| 2 | [input](2_input.ipynb) | `input()`으로 값 입력받기 | [열기](https://colab.research.google.com/github/tigerjk9/python-basic-grammer/blob/master/2_input.ipynb) |
| 3 | [변수](3_%EB%B3%80%EC%88%98.ipynb) | 변수 만들기, 숫자와 문자열 더하기(오류 예시), `int()`·`str()`·`float()` 변환, 참/거짓(bool) | [열기](https://colab.research.google.com/github/tigerjk9/python-basic-grammer/blob/master/3_%EB%B3%80%EC%88%98.ipynb) |
| 4 | [자료형](4_%EC%9E%90%EB%A3%8C%ED%98%95.ipynb) | 리스트(인덱스·슬라이싱·`append`), 튜플(값 바꾸기 오류 예시), 딕셔너리, 집합 | [열기](https://colab.research.google.com/github/tigerjk9/python-basic-grammer/blob/master/4_%EC%9E%90%EB%A3%8C%ED%98%95.ipynb) |
| 5 | [연산](5_%EC%97%B0%EC%82%B0.ipynb) | 사칙연산, 거듭제곱, 몫·나머지, `or`·`and`·`not`, 비교 연산, `in` | [열기](https://colab.research.google.com/github/tigerjk9/python-basic-grammer/blob/master/5_%EC%97%B0%EC%82%B0.ipynb) |
| 6 | [조건문](6_%EC%A1%B0%EA%B1%B4%EB%AC%B8.ipynb) | `if`·`elif`·`else`, 조건 두 개 묶기, `in`·`not in`으로 포함 여부 확인 | [열기](https://colab.research.google.com/github/tigerjk9/python-basic-grammer/blob/master/6_%EC%A1%B0%EA%B1%B4%EB%AC%B8.ipynb) |
| 7 | [반복문](7_%EB%B0%98%EB%B3%B5%EB%AC%B8.ipynb) | `for`와 `range()`, 리스트·문자열 반복, `enumerate()`, 리스트 컴프리헨션, `while`·`break` | [열기](https://colab.research.google.com/github/tigerjk9/python-basic-grammer/blob/master/7_%EB%B0%98%EB%B3%B5%EB%AC%B8.ipynb) |
| 8 | [오류및예외처리](8_%EC%98%A4%EB%A5%98%EB%B0%8F%EC%98%88%EC%99%B8%EC%B2%98%EB%A6%AC.ipynb) | 오류 예시(NameError), `try`·`except`, `pass`, 오류 원인 출력하기 | [열기](https://colab.research.google.com/github/tigerjk9/python-basic-grammer/blob/master/8_%EC%98%A4%EB%A5%98%EB%B0%8F%EC%98%88%EC%99%B8%EC%B2%98%EB%A6%AC.ipynb) |
| 9 | [함수](9_%ED%95%A8%EC%88%98.ipynb) | `def`로 함수 만들기, `return`, 값 두 개 돌려받기, `_`로 값 버리기 | [열기](https://colab.research.google.com/github/tigerjk9/python-basic-grammer/blob/master/9_%ED%95%A8%EC%88%98.ipynb) |
| 10 | [클래스](10_%ED%81%B4%EB%9E%98%EC%8A%A4.ipynb) | `class`, `__init__`, 상속과 `super()` | [열기](https://colab.research.google.com/github/tigerjk9/python-basic-grammer/blob/master/10_%ED%81%B4%EB%9E%98%EC%8A%A4.ipynb) |
| 11 | [주석](11_%EC%A3%BC%EC%84%9D.ipynb) | `#` 주석, 따옴표 3개로 여러 줄 쓰기, `Ctrl + /` 단축키 | [열기](https://colab.research.google.com/github/tigerjk9/python-basic-grammer/blob/master/11_%EC%A3%BC%EC%84%9D.ipynb) |
| 12 | [import](12_import.ipynb) | `import random`, `as`로 별명 붙이기, `from … import` | [열기](https://colab.research.google.com/github/tigerjk9/python-basic-grammer/blob/master/12_import.ipynb) |

## 실행하는 법

### 1. Colab에서 바로 열기 (설치 없음)
위 표의 **열기**를 누르면 Google Colab에서 노트북이 열립니다.
Google 계정으로 로그인한 뒤 칸을 하나씩 눌러 실행(`Shift + Enter`)하세요.
고친 내용을 남기고 싶으면 **파일 → Drive에 사본 저장**을 누르세요.

### 2. 내 컴퓨터에서 열기
1. 파이썬 3.8 이상을 설치합니다.
2. 이 저장소를 내려받습니다(초록색 **Code → Download ZIP** 후 압축 풀기, 또는 `git clone`).
3. 아래 둘 중 하나로 엽니다.
   - **VS Code**: Python·Jupyter 확장을 설치한 뒤 `.ipynb` 파일을 열고, 오른쪽 위에서 파이썬을 고릅니다.
   - **주피터 노트북**: 터미널에서 다음 두 줄을 실행하면 브라우저가 열립니다.

     ```bash
     pip install notebook
     jupyter notebook
     ```

따로 설치할 라이브러리는 없습니다. 모두 파이썬에 들어 있는 기능만 씁니다.

## 실행할 때 알아 둘 것

- **일부러 오류를 내는 칸이 있습니다.** 오류가 어떻게 생기는지 보여 주려는 칸입니다.
  - `3_변수` 둘째 칸: 숫자와 문자열을 더하면 `TypeError`
  - `4_자료형` 일곱째 칸: 튜플 값을 바꾸면 `TypeError`
  - `8_오류및예외처리` 첫째 칸: 없는 이름을 쓰면 `NameError`

  **모두 실행**을 누르면 이 칸에서 멈출 수 있습니다. 오류 메시지를 읽어 본 뒤 다음 칸부터 이어서 실행하세요.
  이 세 칸에는 `raises-exception` 태그를 달아 두어, 노트북을 자동으로 실행하는 도구(nbconvert 등)는 멈추지 않고 넘어갑니다.
- **`2_input`은 실행하면 입력창이 뜹니다.** 값을 입력하고 `Enter`를 눌러야 다음 칸으로 넘어갑니다.
- **`12_import`의 숫자는 실행할 때마다 달라집니다.** 무작위 수(`random`)를 뽑기 때문입니다.
- 노트북에 저장된 결과와 실행 번호(`[1]`, `[2]` …)가 순서대로가 아닐 수 있습니다. 직접 위에서부터 다시 실행하면 차례대로 맞춰집니다.
