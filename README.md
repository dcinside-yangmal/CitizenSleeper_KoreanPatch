# Citizen Sleeper 비공식 한국어 패치 · Steam 1.4.14 대응판

게임이 업데이트된 뒤 기존 한글패치가 적용되지 않아, 구 패치의 번역과 글꼴을 Windows Steam판 **1.4.14 (Build ID 24320660)**에 맞춰 이식했습니다. 기존 번역을 바탕으로 현재 빌드의 대사와 퀘스트 데이터를 연결했고, 업데이트로 별도 텍스트 표로 분리된 메뉴와 튜토리얼도 한글로 표시되도록 적용했습니다.

**구 한글패치로 플레이하던 세이브의 호환성은 확인하지 않았습니다.** 기존 세이브가 있다면 패치를 적용하거나 게임에서 불러오기 전에 별도로 백업해 주세요.

## 지원 환경과 확인 범위

- **확인한 환경** · Windows Steam판 게임 버전 1.4.14, Build ID 24320660
- **확인한 화면** · 메인 메뉴, 설정, 직군 선택, 도입부 대사와 선택지, 초반 튜토리얼, 스킬 창, 정거장 지도
- **미검증 범위** · 구 패치 세이브 불러오기, 전체 스토리 분기와 엔딩, 다른 빌드와 플랫폼
- 일부 스킬명과 고유명사 등은 영문으로 표시될 수 있습니다. 게임 업데이트 후에는 패치가 호환되지 않을 수 있습니다.

## 설치 방법

1. 게임을 완전히 종료하고 세이브를 별도 위치에 백업합니다.
2. 구 한글패치를 사용 중이라면 게임을 원복합니다. Steam의 **속성 → 설치된 파일 → 게임 파일 무결성 검사**로 교체된 파일을 복구할 수 있습니다. 이전 패치가 추가한 DLL이나 글꼴이 남아 있다면 해당 패치의 제거 안내에 따라 정리해 주세요. [Steam 고객지원](https://help.steampowered.com/ko/faqs/view/0c48-fcbd-da71-93eb)
3. 설치용 ZIP의 내용물을 한 폴더에 전부 풀고 **APPLY_PATCH.bat**을 실행합니다. 게임이 자동으로 검색되지 않으면 Citizen Sleeper.exe가 있는 폴더를 입력합니다. Steam 라이브러리에서 Citizen Sleeper를 우클릭한 뒤 **관리 → 로컬 파일 보기**를 선택하면 위치를 확인할 수 있습니다.
4. 설치 완료 메시지가 나오면 Steam에서 게임을 실행합니다. 다른 언어로 표시되면 메인 메뉴에서 **언어(Language) → 한국어**를 선택합니다. 기본 영어 슬롯에 한국어가 적용됩니다.

설치 도구는 원본 파일의 SHA-256을 확인한 뒤 차분 데이터를 적용합니다. 게임이 지원 빌드와 다르거나 원본 파일이 변경되어 있으면 설치를 멈춥니다. 통째로 교체할 게임 에셋과 DLL은 ZIP에 담지 않았습니다.

GitHub Releases에서 배포하는 경우 **Assets**에 첨부된 설치용 ZIP을 사용해 주세요. GitHub가 자동 생성하는 소스 코드 압축 파일과 글꼴 전용 ZIP은 설치본과 용도가 다릅니다.

## 제거 및 원상복구

게임을 종료하고 압축을 푼 폴더에서 **RESTORE_ORIGINAL.bat**을 실행합니다. 설치 도구는 게임 설치 폴더의 **CitizenSleeperKoreanPatch_Backup_24320660**에 보관한 원본으로 복구하고, 설치 과정에서 추가한 DLL과 글꼴 파일을 제거합니다. 패치를 제거하기 전까지 원본 백업 폴더를 보관해 주세요.

게임이 업데이트되거나 파일이 바뀌어 자동 복구가 멈춘 경우 Steam에서 무결성 검사를 실행합니다. 이전 설치에 사용한 추가 파일을 직접 정리할 때는 게임 설치 폴더의 **Citizen Sleeper_Data/Managed/CitizenSleeperKorean.dll** 및 **Citizen Sleeper_Data/StreamingAssets**의 **CitizenSleeperKorean-487.gz**, **CitizenSleeperKorean-488.gz**, **CitizenSleeperKorean-489.gz**, **CitizenSleeperKorean-490.gz**만 확인해 제거하세요.

## 원작과 기존 한글패치

- 원작 **Citizen Sleeper** · 개발 Jump Over the Age, 배급 Fellow Traveller. [Steam 상점](https://store.steampowered.com/app/1578650/Citizen_Sleeper/)
- 기존 한국어 번역 · 구 한글패치 제작진. [원본 한글패치 공개 글](https://gall.dcinside.com/mgallery/board/view/?id=indiegame&no=76914) · [kyul1104의 Steam 배포 안내](https://steamcommunity.com/app/1578650/positivereviews/?browsefilter=toprated&l=koreana)
- Steam 1.4.14 호환 이식 · [dcinside-yangmal](https://github.com/dcinside-yangmal/)

## 글꼴 및 제3자 라이선스

이식판에는 마루 부리 Light·ExtraLight, 나눔스퀘어 네오 Heavy, Pretendard Light 기반의 한글 글꼴 아틀라스를 사용합니다. 배포용 아틀라스에는 예약 글꼴명과 다른 이름을 부여했으며, 글꼴의 저작권 고지와 SIL Open Font License 1.1 영문 전문은 **LICENSES** 폴더에 동봉합니다.

- [네이버 글꼴 공식 라이선스](https://help.naver.com/service/30016/contents/18088?lang=ko&osType=PC)
- [Pretendard 공식 라이선스](https://github.com/orioncactus/pretendard/blob/main/LICENSE)

Windows의 맑은 고딕은 일부 글자가 아틀라스에 없을 때 시스템에 설치된 글꼴을 불러오는 방식으로 사용합니다. 맑은 고딕 글꼴 파일은 패치에 포함하지 않습니다.

## AI 사용 고지

OpenAI Codex를 사용해 구 패치와 현재 빌드의 파일을 비교하고, 번역문과 글꼴을 이식했습니다. 호환 작업에 필요한 메뉴·튜토리얼 문구의 번역과 수정, 패치 코드 작성, 파일 검증, 문서 작성에도 활용했습니다. 기존 한국어 번역의 제작 크레딧은 구 한글패치 제작진에게 있습니다.

## 비상업 배포 및 면책

이 패치는 무료로 제공하는 비상업적 팬 제작물입니다. 원작 게임과 기존 번역에 관한 권리는 각 권리자에게 있습니다. 글꼴의 OFL 1.1은 해당 글꼴 데이터에 적용됩니다.

패치는 별도의 보증 없이 제공됩니다. 적용 전 백업과 사용 여부는 이용자가 판단해 주세요. 관련 법령이 허용하는 범위에서 패치 사용으로 발생하는 실행 오류, 저장 데이터 손실, 진행 문제 등에 대한 책임은 이용자에게 있습니다.

