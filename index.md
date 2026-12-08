---
layout: default
title: Smart Worklog for Revit
description: BIM 연계 스마트 작업일보 연구 소프트웨어
---

# Smart Worklog for Revit 

> **BIM 연계 스마트 작업일보 시스템**
>
> Revit 기반으로 작업기록 입력, 부재 이력 조회, 전체 작업기록 관리, 아카이브 패키지 생성까지 지원하는 연구용 소프트웨어입니다.

[**⬇ Download for Windows**](https://github.com/junyang641/junyang641.github.io/releases/latest/download/SmartWorklog-Revit.Setup.exe)
&nbsp;&nbsp;|&nbsp;&nbsp;
[**📦 All Releases**](https://github.com/junyang641/junyang641.github.io/releases)
&nbsp;&nbsp;|&nbsp;&nbsp;
[**🐞 Report Issues**](https://github.com/junyang641/junyang642.github.io/issues)

---

## Overview

Smart Worklog for Revit은 건설현장의 작업 기록을 표준화하고, BIM 모델과 연계하여  
공사 진행 현황을 보다 체계적으로 관리할 수 있도록 지원하는 Revit 애드인입니다.

### Key Features

| 기능 | 설명 |
| :--- | :--- |
| Quick Worklog | 작업 일시, 공종, 상태를 빠르게 입력 |
| Element History | 선택한 부재의 작업기록 이력 조회 |
| All Worklogs | 전체 작업기록 통합 조회 |
| Complete & Archive | 작업기록 처리와 아카이브 패키지 생성 동시 수행 |
| Export Package | 아카이브 ZIP 파일 별도 내보내기 |
| Local Data Storage | 작업기록 로컬 저장 및 백업 가능 |

---

## Installation

### 설치 방법

1. Windows에 **Revit**이 설치되어 있는지 확인하고 Revit을 종료합니다. 권장 버전은 2026.2 버전입니다.
2. 배포받은 설치 파일을 실행합니다.
3. `Revit installation folder`를 비워 둔 채 `Install`을 누르면 설치된 Revit을 자동으로 찾습니다.  
   자동으로 찾지 못하면 `Browse...`에서 `Revit.exe`가 있는 폴더를 선택합니다.  
   기본 경로는 `C:\Program Files\Autodesk\Revit 2026`입니다.
4. 설치가 끝나면 Revit을 다시 실행하여 **`Smart Worklog` 탭**이 보이는지 확인합니다.

> 설치 EXE는 다운로드 폴더에서 실행해도 됩니다.  
> 애드인 파일을 Revit 폴더에 직접 복사할 필요가 없으며,  
> 별도의 ZIP 압축 해제나 Python 설치도 필요하지 않습니다.

---

## Quick Start

### 기본 사용법

1. Revit에서 모델을 열고 기록할 부재를 선택합니다.
2. **`Smart Worklog → Quick Worklog`**에서 작업 일시, 공종, 작업 상태를 입력하고 저장합니다.
3. **`Element History`**에서 선택한 부재의 기록을, **`All Worklogs`**에서 전체 기록을 확인합니다.
4. 작업기록 처리와 아카이브 생성을 함께 진행하려면 **`Complete & Archive`**를 사용합니다.
5. 아카이브 ZIP만 별도로 내보내려면 **`Export Package`**를 사용합니다.
6. **`Export Folder`**에서 내보낸 ZIP을 확인합니다.  
   기본 저장 위치는 `문서\SmartWorklog\Archive Packages`이며 내보낼 때 변경할 수 있습니다.

---

## Notes

### 주의사항

- 이 설치 파일은 **Revit 2026.2용**입니다.
- 설치 중에는 약 **1.3 GB의 디스크 여유 공간**을 권장합니다.
- 애드인은 **현재 Windows 계정에만 설치**됩니다. 사용하는 계정에서 설치하고 Revit을 실행하세요.
- 작업기록은 `%LOCALAPPDATA%\SmartWorklog\Data`에 저장됩니다.
- PC를 바꾸기 전에는 이 폴더와 내보낸 ZIP을 **별도로 백업**하세요.
- 이 EXE에는 **웹 아카이브 시스템이 포함되지 않습니다**.
- 내보낸 ZIP을 웹에서 보려면 **별도로 운영되는 아카이브 시스템**이 필요합니다.

---

## Uninstall

### 제거 방법

1. Revit을 종료합니다.
2. **Windows 설정 → 앱 → 설치된 앱**으로 이동합니다.
3. **`Smart Worklog for Revit 2026.2`**를 찾아 제거합니다.

> 제거하더라도 작업기록과 내보낸 ZIP은 자동 삭제되지 않습니다.

---

## Data & Backup

| 항목 | 경로 / 설명 |
| :--- | :--- |
| 작업기록 저장 위치 | `%LOCALAPPDATA%\SmartWorklog\Data` |
| 기본 내보내기 위치 | `문서\SmartWorklog\Archive Packages` |
| 백업 권장 항목 | 작업기록 폴더 + 내보낸 ZIP 파일 |

---

## Release Information

| 항목 | 내용 |
| :--- | :--- |
| Software Name | Smart Worklog for Revit |
| Version | 2026.2 / v1.0.0-beta.3 |
| Platform | Windows |
| Host Application | Autodesk Revit 2026.2 |
| Distribution | GitHub Releases |

[**전체 버전 및 릴리스 노트 보기**](https://github.com/junyang641/junyang641.github.io/releases)

---

## Research

본 소프트웨어는 BIM 기반 건설사업관리 및 현장 작업기록의 디지털화를 위한 연구의 일환으로 개발되었습니다.

- **Developer:** 박준양
- **Affiliation:** ICCM Lab, Ajou University
- **Field:** Construction Management · BIM · Digital Worklog

[**ICCM Lab 소개**](https://aucem.ajou.ac.kr/introduction/research/iccm-lab)

---

## Contact

오류 제보 및 개선 요청은 GitHub Issues를 이용해 주세요.

[**Go to GitHub Issues**](https://github.com/junyang641/junyang641.github.io/issues)

---

## License & Disclaimer

본 소프트웨어는 연구 목적으로 개발되었습니다.  
실제 프로젝트에 적용하기 전에는 별도의 검증과 데이터 백업을 권장합니다.

---

**Smart Worklog for Revit**  
Developed by Junyang Park · ICCM Lab, Ajou University
