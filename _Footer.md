# 안녕하세요! SnapFig 백엔드 시스템에 오신 것을 환영합니다.

## 이 가이드는 SnapFig 백엔드 시스템을 성공적으로 설치하고, 설정하며, 기본 API 기능을 사용하는 방법을 단계별로 안내합니다. 이 가이드를 통해 여러분은 자신의 PDF 문서에서 텍스트와 시각적 요소를 분석하고 연결하는 강력한 기능을 활용할 수 있게 될 것입니다.

### 목차
### [사전 요구사항](https://www.google.com/search?q=%231-%EC%82%AC%EC%A0%84-%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD)
### [설치 및 설정](https://www.google.com/search?q=%232-%EC%84%A4%EC%B9%98-%EB%B0%8F-%EC%84%A4%EC%A0%95)
### [서버 실행](https://www.google.com/search?q=%233-%EC%84%9C%EB%B2%84-%EC%8B%A4%ED%96%89)
### [기본 API 사용법](https://www.google.com/search?q=%234-%EA%B8%B0%EB%B3%B8-api-%EC%82%AC%EC%9A%A9%EB%B2%95)
### [자주 묻는 질문 (FAQ)](https://www.google.com/search?q=%235-%EC%9E%90%EC%A3%BC-%EB%AC%BB%EB%8A%94-%EC%A7%88%EB%AC%B8-faq)
## 1. 사전 요구사항
SnapFig를 설치하고 실행하기 전에, 여러분의 개발 환경에 아래의 프로그램들이 설치되어 있는지 확인해주세요.

Python: 버전 3.8 이상
Git: 소스 코드를 내려받기 위해 필요합니다.

Tesseract OCR 엔진: PDF 내 이미지에서 텍스트를 추출하기 위한 필수 외부 프로그램입니다.

중요: Tesseract를 설치한 후, 시스템의 PATH 환경 변수에 실행 파일 경로를 반드시 추가해야 합니다.

## 2. 설치 및 설정 요구사항이 모두 준비되었다면, 다음 단계에 따라 프로젝트를 설정합니다.

### 1단계: 프로젝트 저장소 복제 (Clone)

터미널을 열고 다음 명령어를 실행하여 프로젝트 코드를 여러분의 로컬 컴퓨터로 가져옵니다.

Bash

git clone [Repository-URL]

cd Snapfig-Backend

### 2단계: 가상환경 생성 및 활성화

프로젝트별 의존성을 관리하기 위해 가상환경을 사용하는 것을 강력히 권장합니다.

Bash

가상환경 생성

python -m venv venv

가상환경 활성화 (macOS/Linux)

source venv/bin/activate

가상환경 활성화 (Windows)

.\venv\Scripts\activate

### 3단계: 의존성 라이브러리 설치

프로젝트에 필요한 모든 파이썬 라이브러리를 requirements.txt 파일을 통해 한 번에 설치합니다.

Bash

pip install -r requirements.txt

### 4단계: SpaCy 언어 모델 다운로드

텍스트 분석에 사용될 한국어 언어 모델을 다운로드합니다.

Bash

python -m spacy download ko_core_news_lg

## 3. 서버 실행
모든 설정이 완료되었습니다! 이제 다음 명령어를 통해 로컬에서 API 서버를 실행할 수 있습니다.

Bash

python -m src.main

서버가 성공적으로 실행되면, 터미널에 * Running on http://127.0.0.1:5000 와 같은 메시지가 나타납니다. 이제 SnapFig API를 사용할 준비가 되었습니다.

## 4. 기본 API 사용법
SnapFig의 핵심 기능은 PDF 문서를 업로드하여 분석하는 것입니다. curl이나 Python 코드를 통해 API를 테스트할 수 있습니다.

주요 엔드포인트: POST /api/v1/process

이 엔드포인트는 PDF 파일을 받아 문서 내 문단 구조, 주석, 그림 등의 요소들을 분석하고 그 결과를 JSON 형태로 반환합니다.

cURL 예제

Bash

curl -X POST \
  http://localhost:5000/api/v1/process \
  -H "Content-Type: multipart/form-data" \
  -F "file=@/경로/내/문서.pdf"
Python (requests) 예제

아래는 Python 스크립트를 통해 PDF 파일을 서버로 보내고 분석 결과를 받는 예제입니다.

Python

import requests
import json

### 분석할 PDF 파일 경로
pdf_path = "your_document.pdf"

### SnapFig API 서버 주소
api_url = "http://localhost:5000/api/v1/process"

try:
    with open(pdf_path, "rb") as pdf_file:
        files = {"file": (pdf_path, pdf_file, "application/pdf")}
        
        # API에 POST 요청 보내기
        response = requests.post(api_url, files=files)
        response.raise_for_status()  # 요청 실패 시 예외 발생

        # 반환된 JSON 결과 파싱
        analysis_result = response.json()

        # 결과 출력
        print("✅ 문서 분석 성공!")
        print(json.dumps(analysis_result, indent=2, ensure_ascii=False))

except FileNotFoundError:
    print(f"❌ 오류: '{pdf_path}' 파일을 찾을 수 없습니다.")
except requests.exceptions.RequestException as e:
    print(f"❌ API 요청 오류: {e}")

분석 결과 활용하기
/process API를 통해 받은 JSON 결과에는 문서의 모든 구조와 감지된 요소(interactive_elements)들의 정보가 포함되어 있습니다. 예를 들어, 특정 그림의 xref 값을 확인한 후, 이 값을 /api/v1/summarize/figure 엔드포인트에 전달하여 해당 그림에 대한 요약 정보를 요청하는 등 후속 작업을 수행할 수 있습니다.

## 5. 자주 묻는 질문 (FAQ)

Q: TesseractNotFoundError 또는 tesseract is not installed or it's not in your PATH 오류가 발생합니다.
A: 이 오류는 Tesseract OCR 엔진이 설치되지 않았거나, 설치되었더라도 시스템의 PATH 환경 변수에 등록되지 않았기 때문입니다. Tesseract를 [공식 홈페이지](https://github.com/tesseract-ocr/tesseract)에서 다운로드하여 설치한 후, 설치 경로를 PATH에 추가해주세요.

Q: 서버 실행 시 ModuleNotFoundError가 발생합니다.
A: pip install -r requirements.txt 명령어를 통해 모든 의존성 라이브러리가 올바르게 설치되었는지 다시 한번 확인해주세요. 또한, 가상환경이 활성화된 상태에서 서버를 실행하고 있는지 확인하는 것이 중요합니다.

Q: API에 파일을 업로드했는데 500 내부 서버 오류가 발생합니다.
A: 업로드한 파일이 유효한 PDF 파일이 맞는지 확인해주세요. 또한, 서버를 실행한 터미널에 출력되는 오류 로그를 확인하면 문제의 원인을 파악하는 데 큰 도움이 됩니다.