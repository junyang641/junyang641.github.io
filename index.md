---
layout: default
title: Smart Worklog for Revit
description: BIM 연계 스마트 작업일보 연구 소프트웨어
---

<!--
배포 전 확인 사항
1. 프로그램명은 공개 릴리스의 명칭을 반영했습니다.
2. 홈페이지와 설치 파일 배포 저장소가 동일하다는 가정입니다.
   저장소가 다르면 아래 repo_url에 실제 공개 배포 저장소 주소를 지정하세요.
3. 지원 Revit 버전, 설치 파일 형식, 실행 조건, 라이선스 및 설치 절차를 확인하세요.
4. 스크린샷, 논문 DOI, 문의처는 확정 후 추가하세요.
-->
{% assign repo_url = "https://github.com/junyang641/junyang12.github.io" %}

# Smart Worklog for Revit

### Smarter Worklogs. Better Construction.

**BIM 연계 스마트 작업일보 시스템**

건설현장의 작업 기록을 표준화하고 BIM 모델과 연결하여 공사 진행 현황을 시각적으로 파악할 수 있도록 지원하는 연구용 소프트웨어입니다.

[**↓ v1.0 설치 파일 다운로드**](https://github.com/junyang641/junyang12.github.io/releases/download/Download/SmartWorklog-Revit.Setup.exe) · [전체 릴리스]({{ repo_url }}/releases) · [설치 안내](#installation)

Windows · Autodesk Revit Add-in · Research Software

<!-- 실제 화면 준비 후 주석을 해제하세요.
![Smart Worklog for Revit 실행 화면](assets/images/overview.png)
-->

---

[Overview](#overview) · [Features](#features) · [Download](#download) · [Installation](#installation) · [Documentation](#documentation) · [Release Notes](#release-notes) · [Research](#research) · [Contact](#contact)

## Overview

기존 작업일보에 기록된 현장 정보를 BIM 환경에서 활용할 수 있도록 작업 기록의 입력, 데이터 표준화, 모델 객체 연계 및 공정 현황 시각화를 지원합니다.

**작업 기록 입력 → 데이터 정제 및 표준화 → BIM 객체 연계 → 진행 현황 시각화 → 보고서 및 이력 관리**

## Features

| 주요 기능 | 설명 |
| :--- | :--- |
| Digital Worklog | 작업일, 공종, 작업 내용, 층, 구역, 인원 및 비고 등 현장 정보 기록 |
| BIM Integration | 작업 기록과 BIM 모델 객체의 식별자 기반 연계 |
| Progress Visualization | 작업 상태에 따른 BIM 객체 색상 시각화 |
| Data Standardization | 데이터 정규화, 중복 제거 및 품질 검토 |
| History Management | 작업 기록 조회 및 이력 관리 |
| Report Export | 작업 기록의 PDF 및 Excel 출력 지원 |

### Work Status

| 상태 | 의미 |
| :--- | :--- |
| Planned | 예정 |
| In Progress | 진행 중 |
| Completed | 완료 |
| Delayed | 지연 |

## Download

### Autodesk Revit Add-in

**[↓ v1.0 설치 파일 다운로드](https://github.com/junyang641/junyang12.github.io/releases/download/Download/SmartWorklog-Revit.Setup.exe)**

위 링크를 클릭하면 Windows 설치 파일을 직접 다운로드할 수 있습니다.

| 항목 | 정보 |
| :--- | :--- |
| 운영체제 | Windows |
| 호스트 프로그램 | Autodesk Revit |
| 지원 Revit 버전 | 릴리스별 안내 참조 |
| 배포 버전 | v1.0 (2026-12-08) |
| 설치 파일 | SmartWorklog-Revit.Setup.exe (약 395 MiB) |
| 이용 조건 | 배포 시 별도 안내 |

[이전 버전 및 전체 다운로드 목록]({{(https://github.com/junyang641/junyang12.github.io/releases)}}/releases)

### Archive System

**Coming Soon — 개발 중**

현재 아카이브 시스템은 개발 중에 있으며 Revit Add-in과 연계되어 시공관리를 할 수 있도록 준비 중에 있습니다.

## Installation

설치 방식과 지원 환경은 공개 버전에 따라 달라질 수 있습니다. 아래는 일반적인 설치 흐름이며, 구체적인 절차는 릴리스별 안내를 우선합니다.

1. [공식 릴리스]({{ repo_url }}/releases/tag/Download)에서 시스템 요구사항을 확인합니다.
2. 사용 중인 Revit 버전에 맞는 설치 파일을 다운로드합니다.
3. Revit을 종료하고 해당 릴리스의 설치 안내를 따릅니다.
4. Revit을 실행하여 Add-in이 정상적으로 로드되는지 확인합니다.
5. 별도의 테스트 모델에서 프로그램의 동작을 확인한 후 사용합니다.

## Documentation

사용자 매뉴얼과 상세 기술 문서는 준비 후 공개할 예정입니다.

<!-- 문서 공개 후 주석을 해제하고 실제 파일 경로로 수정하세요.
- [설치 매뉴얼](docs/installation.pdf)
- [사용자 매뉴얼](docs/user-guide.pdf)
- [샘플 데이터 및 테스트 모델](docs/sample-data.md)
-->

## Release Notes

버전별 기능 개선, 오류 수정, 호환성 및 설치 관련 변경 사항은 GitHub Releases에서 확인할 수 있습니다.

**[전체 업데이트 내역 보기](https://github.com/junyang641/junyang12.github.io/releases)**

## Research

본 소프트웨어는 BIM 기반 건설사업관리 및 현장 작업기록의 디지털화를 위한 연구의 일환으로 개발되고 있습니다.

| 항목 | 내용 |
| :--- | :--- |
| 개발자 | 박준양 |
| 소속 | 아주대학교 스마트융합건축학과 건설관리연구실 (ICCM Lab) |
| 연구 분야 | Construction Management · BIM · Digital Worklog |

[ICCM Lab 소개](https://aucem.ajou.ac.kr/introduction/research/iccm-lab)

관련 논문 및 학술 자료는 공개 가능한 서지정보가 확정된 후 추가할 예정입니다.

## Contact

프로그램 사용 중 발견한 오류 또는 개선 제안은 아래 경로를 이용해 주세요.

[오류 제보 및 기능 제안 (GitHub Issues)]({{ repo_url }}/issues)

제보 시 사용 중인 프로그램 버전, Revit 버전, 오류 발생 상황을 함께 기재해 주세요. 실제 프로젝트의 기밀 정보나 개인정보가 포함된 파일은 첨부하지 마세요.

## License & Disclaimer

본 소프트웨어는 연구 목적으로 개발되었습니다. 사용 및 재배포 조건은 각 공개 릴리스에 명시된 라이선스를 확인해 주세요. 별도의 라이선스가 명시되기 전까지 소스코드 또는 설치 파일의 재배포 권한이 부여된 것으로 간주하지 않습니다.

실제 프로젝트에 적용하기 전에 데이터 백업 및 별도의 검증을 권장합니다.

---

**Smart Worklog for Revit**  
Developed by Junyang Park · ICCM Lab, Ajou University
