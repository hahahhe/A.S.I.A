<img src="static/img/logo.png" align="left" width="100" style="margin-right: 10px;"/>

# A.S.I.A

**영상에서 객체를 찾아 어울리는 효과음을 만들고, 등장하는 시점에 맞춰 넣어 주는 웹 애플리케이션**

[데모 영상 보기](https://youtu.be/WJXArTy-frs)

<br clear="left"/>

4인 팀 프로젝트로 만들었고, 2026년에 한 파일이던 서버 코드를 역할별로 나누는 리팩토링을 했습니다.

## 주요 기능

- **효과음 자동 생성**: 영상을 올리면 객체 탐지, 장면 설명, 효과음 생성, 합성까지 이어서 처리합니다.
- **효과음 교체**: 탐지한 객체 이름으로 [Freesound](https://freesound.org)를 검색해 다른 효과음으로 바꿀 수 있습니다.
- **타임라인 편집**: 효과음의 위치와 길이를 조절한 뒤 영상으로 다시 합칩니다.

## 처리 흐름

```mermaid
flowchart LR
    A["영상 업로드"] --> B["튜닝한 YOLOv5<br/>프레임별 객체 탐지"]
    B --> C["등장 구간 계산<br/>1초 이상만 사용"]
    C --> D["구간 중간 장면 캡처"]
    D --> E["Kosmos-2<br/>장면 설명 생성"]
    E --> F["AudioLDM<br/>효과음 생성"]
    F --> G["MoviePy<br/>구간에 맞춰 합성"]
```

0.7초 이내로 끊긴 등장 구간은 하나로 이어, 탐지가 잠깐 끊겨도 효과음이 잘게 나뉘지 않게 합니다.

| 단계 | API | 코드 |
| --- | --- | --- |
| 업로드 | `POST /upload/video` | `routes/video.py` |
| 탐지, 구간 계산, 캡처 | `POST /process/labels` | `services/detection.py` |
| 장면 설명, 효과음 생성 | `POST /process/audio` | `services/caption.py`, `services/audio.py` |
| 최종 영상 합성 | `POST /finalize/video` | `services/video.py` |
| 편집 결과 합성 | `POST /merge` | `services/video.py` |

단계 사이에 오가는 데이터 형식은 [Data Flow.md](Data%20Flow.md)에 정리했습니다.

## 옛날 영상에 맞춘 객체 탐지

기본 YOLOv5는 화질이 낮고 낡은 영상 속 객체를 제대로 인식하지 못했습니다. 그래서 옛날 영상에 나오는 객체를 정해, 일부러 화질을 낮춘 이미지와 추가로 모은 이미지로 튜닝한 `oldfilm.pt`를 만들었습니다.

| 항목 | 값 |
| --- | --- |
| 기반 모델 | YOLOv5s |
| 탐지 대상 | `horse`, `wheel`, `train` |
| 학습 설정 | 50 epoch, 입력 크기 640, 배치 크기 16 |

## 리팩토링

기존에는 라우팅, 모델 불러오기, 영상 처리가 모두 475줄짜리 `app.py` 하나에 있었습니다. 한 기능을 고치려면 파일 전체를 읽어야 했고, 단계마다 바뀌는 데이터 형식도 코드를 따라가며 확인해야 했습니다.

| | 이전 | 이후 |
| --- | --- | --- |
| 구조 | `app.py` 한 파일 (475줄) | `routes`, `services`, `models`로 분리 (`app.py` 34줄) |
| 라우팅 | `app`에 직접 등록 | 영상·오디오 Blueprint |
| 데이터 형식 | 문서 없음 | 문서화하고 `TypedDict`로 정의 |
| API 키 | 코드에 직접 작성 | 환경 변수 |
| 라이브러리 | MoviePy 1.x 방식 | MoviePy 2.x, Transformers 5.x에 맞게 수정 |
| 탐지·캡션 모델 | CPU 고정 | GPU가 있으면 GPU 사용 |

```text
app.py              앱 생성, Blueprint 등록
config.py           설정
routes/             요청과 응답 처리
  video.py          업로드, 탐지, 합성
  audio.py          효과음 생성, Freesound 검색·다운로드
services/           모델 실행과 영상·음성 처리
  detection.py      YOLOv5 탐지, 등장 구간 계산, 캡처
  caption.py        Kosmos-2 장면 설명
  audio.py          AudioLDM 효과음 생성
  video.py          MoviePy 합성
models/schemas.py   단계별 데이터 형식
templates/, static/ 화면
oldfilm.pt          옛날 영상에 맞춰 튜닝한 YOLOv5 가중치
```

## 실행 방법

Windows 11, Python 3.12, RTX 4060 Ti 16GB에서 확인했습니다. 모델을 모두 불러오면 GPU 메모리를 약 8GB 사용합니다.

```powershell
git clone https://github.com/hahahhe/A.S.I.A.git
cd A.S.I.A
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
flask --app app run
```

- `.env`의 `FREESOUND_API_KEY`에 [Freesound에서 발급받은 키](https://freesound.org/apiv2/apply)를 넣습니다. 효과음 검색과 다운로드에만 쓰입니다.
- 처음 실행하면 Kosmos-2와 AudioLDM 모델을 약 9GB 내려받습니다.
- 실행 후 `http://127.0.0.1:5000`으로 접속합니다.

## 알려진 문제

- 텍스트를 입력해 효과음을 만드는 기능은 AudioLDM2와 현재 Transformers 버전이 맞지 않아 동작하지 않습니다.
- 타임라인에서 효과음을 누르면 항목과 관계없이 마지막 효과음이 재생됩니다.
- 교체한 효과음은 편집 화면에서 미리 들을 수 없습니다. 합성한 영상에는 들어갑니다.
- 효과음을 교체하면 타임라인의 재생 위치 표시가 사라집니다.

## 사용 모델과 라이선스

| 모델 | 용도 | 라이선스 |
| --- | --- | --- |
| YOLOv5 | 객체 탐지 | AGPLv3 |
| Kosmos-2-patch14-224 | 장면 설명 | MIT |
| AudioLDM-m-full | 효과음 생성 | CC BY-NC-SA 4.0 |

자세한 내용은 [LICENSE](LICENSE)를 참고하세요.

## 팀원

- [최준혁](https://github.com/hahahhe): 팀장, YOLOv5 튜닝, 코드 통합 및 Flask API 연결
- [나희진](https://github.com/skgmlwls): 오디오 편집 기능
- [이수근](https://github.com/lsugeun): 모델 적용, Python 개발
- [장기원](https://github.com/wkdrldnjs): API로 오디오 목록 가져오기
