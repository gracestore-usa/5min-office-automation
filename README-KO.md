# 퇴근 5분 업무자동화 | 5-Minute Office Automation

**엑셀과 구글 시트에서 반복하는 일을 AI와 함께 줄이는 무료 Agent Skill.**  
직장인이라면 개발 경험 없이도 시작할 수 있습니다.

[유튜브 퇴근 5분](https://www.youtube.com/@toegeun5min) · [스킬 본문](skills/office-automation/SKILL-KO.md) · [실습 예제](skills/office-automation/EXAMPLES-KO.md)

## 무료판 v0.2

| 작업 | 도구 |
|---|---|
| 완료 업무 개수 집계 | COUNTIF |
| 부서별 합계 | SUMIF |
| 조건에 맞는 행 추출 | FILTER |
| 중복 없는 목록 | UNIQUE |
| 코드로 상품명 찾기 | VLOOKUP |
| 중복값 표시 | 조건부 서식 |
| 사진 포함 주간 불량 기록 | 표 설계와 검증 체크리스트 |
| AI 생성 CSV 원본 대조 | ID·금액 예외 검출 스크립트 |

### 사용법
1. 무료판을 다운로드하고 압축을 푼 뒤, Agent Skills를 지원하는 환경에서 `skills/office-automation` 폴더를 스킬 디렉터리에 복사하거나 해당 환경의 가져오기 기능을 사용하세요.
2. 일반 채팅에서는 [SKILL.md](skills/office-automation/SKILL-KO.md)를 첨부하거나 본문을 복사해 요청할 수 있습니다.
3. 예: "첨부한 업무표에서 완료 개수를 집계하고, 원본은 유지해 줘."
4. [실습 예제](skills/office-automation/EXAMPLES-KO.md)의 가상 데이터로 먼저 검증해 보세요.

v0.2에는 ZIP 속 `skills/office-automation/reconcile/` 폴더에 가상 실습 CSV 두 개, 검증 스크립트, 한·영 안내를 추가했습니다. 원본을 유지하며 불일치·누락·중복·추가만 별도 CSV에 저장합니다.

설치 경로와 파일 편집 가능 여부는 AI 환경마다 다릅니다. 연결된 스프레드시트 도구가 없으면 복사할 수식과 적용 위치를 제공합니다.

### 개인정보·안전
실습 자료는 모두 가상입니다. 회사 자료나 계정 정보는 포함하지 않습니다. 실제 파일 작업 전 원본 보존, 민감 정보 제거, 권한 확인을 권장합니다.

### 향후 계획
무료판은 계속 유용하게 유지하고, 복합 보고서·맞춤형 자동화 등은 별도 제품으로 검토할 예정입니다. 아직 유료 상품이나 후원 결제가 개설된 상태는 아닙니다.

---

Free, practical spreadsheet workflows for office workers. Use the included Agent Skill with a compatible assistant, or copy the instructions into a chat. All examples use fictional data.

## 라이선스
[MIT](LICENSE) — 사용·수정·배포 시 저작권 및 라이선스 표시를 유지하세요.
