# 포인트 플랫폼 — 모니터링 · 관측성 담당 포트폴리오

멀티클라우드(AWS 운영 + GCP DR) 금융 포인트 플랫폼 팀 프로젝트에서 **모니터링 · 관측성(Observability)** 을 맡았습니다.
지표 수집부터 대시보드, 알람, 로그 장기 보관(WORM)까지 설계하고 구현했습니다.

- 기간: 2026.11 ~ 2026.12 (5인 팀)
- 원본 레포: [JWDJM/point-infra](https://github.com/JWDJM/point-infra) · [point-backend](https://github.com/JWDJM/point-backend) · [point-frontend](https://github.com/JWDJM/point-frontend)
- 보존용 포크: [bbben2/point-infra](https://github.com/bbben2/point-infra) · [point-backend](https://github.com/bbben2/point-backend) · [point-frontend](https://github.com/bbben2/point-frontend)

## 프로젝트 한 줄 소개

마이데이터 자산 조회(평시) + 출석 · 퀴즈 포인트 이벤트(주 1~2회 트래픽 폭주)를 처리하는 플랫폼.
AWS EKS에서 운영하고, 리전 장애 시 GCP로 전환하는 Pilot Light DR 구조 (목표 RTO ≤ 30분, RPO ≤ 5초).

| 영역 | 기술 |
|---|---|
| 앱 | Spring Boot 4 (Java 21) — 서비스 4개, React + TypeScript |
| 인프라 | AWS EKS · RDS PostgreSQL 16 · ElastiCache, GCP GKE · Cloud SQL (DR) |
| 확장 | Karpenter · KEDA · HPA |
| 자동화 | Terraform · ArgoCD(GitOps) · GitHub Actions |
| **관측성 (담당)** | **kube-prometheus-stack · Grafana · Loki · Alloy · redis-exporter · CloudWatch · S3 Object Lock · Athena** |

## 내가 한 일

### 1. 지표 수집 파이프라인

![지표 수집 파이프라인](images/metrics-pipeline.png)

- 앱(Micrometer) · Redis(redis-exporter) · 쿠버네티스(kube-state-metrics) 지표는 **Prometheus** 가 수집, RDS · ALB · WAF 같은 AWS 관리형 지표는 **CloudWatch** 를 그대로 사용
- 둘을 **Grafana 한 화면** 에 모아, 이상을 본 시간대 그대로 원인을 따라갈 수 있게 구성
- 모니터링 스택 전체를 ArgoCD Application 으로 배포 (Git 이 원본, 클러스터에서 직접 고쳐도 자동 복구)

### 2. 대시보드 — 메인(감지) → 상세(원인)

**Point / 메인** — 위에서부터 알람 현황 → 입구(WAF · ALB) → 서비스(요청 · 응답 코드 · p95/p99) → 용량

![메인 대시보드](images/dashboard-main.png)

**Point / 상세** — 요청 흐름대로 8줄, 평소엔 접어 두고 필요한 줄만 펼쳐 조회

![상세 대시보드 8줄](images/dashboard-detail-rows.png)


| 대시보드 | 목적 | 구성 |
|---|---|---|
| Point / 메인 | 지금 문제가 있나 | 알람 현황 · 요청 · 응답 코드 · **서비스별 p95 · p99 (300 / 500ms 기준선)** · 노드 · DB · Redis |
| Point / 상세 | 왜 그런가 | 요청 흐름대로 **8줄**: 서비스·API → 확장 → 파드·JVM → DB 연결(Hikari) → RDS → Redis·보상 지급 → 입구(ALB·WAF) → 로그 |

- 응답 시간을 **평균에서 p95 · p99 로 교체** — 평균은 일부 사용자의 긴 대기를 가림
- 상세 대시보드는 평소 접어 두고 펼친 줄만 조회 → 조회 부담 감소
- 몇 분 늦게 보이는 RDS(CloudWatch) 지표 대신, 앱 쪽 **Hikari 커넥션 대기** 를 DB 병목의 선행 신호로 배치

### 3. 알람 — P1 · P2 · P3

| 등급 | 의미 | 예 | 재알림 |
|---|---|---|---|
| P1 긴급 | 바로 대응 | 서비스 다운, 5xx 급증(2분 20건), ALB 5xx, RDS 디스크 부족 | 1시간 |
| P2 주의 | 장애로 번지기 전 징후 | p95 300/500ms 초과 지속, 보상 지급 적체, Pending · OOMKilled | 4시간 |
| P3 참고 | 원인 분석 | 보상 지급 실패(DLQ), WAF 스캔 경로, 트래픽 급증 | 12시간 |

- **실패는 즉시, 지연은 지속될 때** — 5xx 급증 · OOM · DLQ 는 1건/즉시, 응답 지연은 조회 2분 · 이벤트 1분 지속 시 알람
- 경로 두 개를 같은 Slack 채널로: Prometheus → **Alertmanager** → Slack / CloudWatch → **SNS → Amazon Q** → Slack (클러스터 장애와 무관하게 AWS 알람 수신)
- 보상 지급 적체는 고정값 대신 **"1천 건 이상이면서 2분 동안 줄지 않음"** 으로 판단해 이벤트 규모와 무관하게 동작

### 4. 로그 — 수집 · 저장 · 1년 보관(WORM)

- 앱 로그: **Alloy → Loki(S3)** — 지표와 같은 Grafana 화면에서 같은 시간대로 조회
- RDS 느린 쿼리 · 락 대기 로그를 CloudWatch Logs 로 내보내기 (바인드 값은 남기지 않음)
- 감사 · 보안 로그(CloudTrail · VPC Flow · RDS · WAF · EKS)는 S3 에 1년, **S3 Object Lock(GOVERNANCE)** 으로 임의 수정 · 삭제 차단 → **Athena SQL** 로 1년 전 로그도 바로 조회
- DR(GCP) 기간 로그: Cloud Logging sink → GCS(60일) → Failback 뒤 S3 아카이브로 이관 — 장애 기간 기록도 끊기지 않게

## 설계 결정

| 결정 | 대안 | 고른 이유 |
|---|---|---|
| 로그 저장소 **Loki** ([ADR-0026](https://github.com/JWDJM/point-infra/blob/main/docs/02-adr/0026-log-stack-alloy-loki.md) 작성) | OpenSearch(ELK), CloudWatch Logs | 검색은 라벨(서비스 · 레벨)로 충분 → 본문 전체 색인 비용 불필요. 지표와 한 화면 |
| 수집기 **Alloy** | Fluent Bit | Loki 공식 수집기, 이후 트레이스(OTLP)까지 같은 에이전트로 확장 가능 |
| 알람 기준 **p95** | 평균, p99 | 평균은 긴 대기를 가리고, p99는 요청 몇 개에도 튀어 오탐이 많음 |
| WORM **GOVERNANCE** | COMPLIANCE | COMPLIANCE 는 root 도 1년간 되돌릴 수 없음 — 잘못된 데이터 · 정리 불가 위험 |
| Grafana **외부 비노출** | ALB 경로 노출 | 팀원과 일반 사용자가 같은 IP 로 들어오는 환경 → 작업 서버 포트 포워딩으로만 접속 |

## 검증 결과

- 로그 스택 PoC (실제 EKS): Alloy → Loki **3,541건 전송, 유실 0**, Alloy 메모리 노드당 42~50MiB
- WORM: 운영 로그 객체가 들어온 시점부터 정확히 1년 뒤까지 GOVERNANCE 로 잠긴 것을 실제 조회로 확인

## 트러블슈팅

| 문제 | 원인 | 해결 |
|---|---|---|
| **P1 알람이 최대 10분 늦게 울림** | 5xx 알람이 5분 평균 + 5분 지속 조건 → P1 목표(5분 내 인지) 미달 | 1건이 곧 문제인 것(5xx 급증 · OOM · DLQ)은 **즉시**, 나머지는 2분 기준 + 짧은 지속 시간으로 혼합 ([#326](https://github.com/JWDJM/point-infra/pull/326)) |
| 상세 대시보드 Hikari 패널 전부 No data | 서비스 변수 기본값이 DB 를 쓰지 않는 event-service | 커넥션 패널은 변수 필터를 빼고 DB 를 쓰는 서비스 전체를 범례로 구분 ([#476](https://github.com/JWDJM/point-infra/pull/476)) |
| CPU throttling 패널이 항상 No data | 앱 컨테이너에 CPU limit 이 없어(burst 허용) throttling 지표 자체가 생기지 않음 | 확장(HPA · KEDA)이 실제로 보는 **requests 대비 CPU 사용률** 로 교체, 60 / 70% 기준선 ([#476](https://github.com/JWDJM/point-infra/pull/476)) |
| RDS 로그 건수 쿼리 오류 | Logs Insights 에서 임시 필드와 `stats` 별칭 이름이 충돌 | 별칭 이름 분리 ([#484](https://github.com/JWDJM/point-infra/pull/484)) |

<details>
<summary>수정 전 화면 — 패널이 비어 있던 상태 (#476 에서 수정)</summary>

④ DB 연결: 서비스 변수 기본값(event-service)이 DB 를 쓰지 않아 전부 No data

![Hikari No data](images/troubleshoot-hikari-nodata.png)

③ 파드 · JVM: CPU limit 이 없어 throttling 지표가 생기지 않음

![throttling No data](images/troubleshoot-throttling-nodata.png)

</details>

## 주요 PR (point-infra, 17개 머지)

| PR | 내용 |
|---|---|
| [#112](https://github.com/JWDJM/point-infra/pull/112) | ADR-0026 — 로그 수집 · 저장을 Alloy + Loki(S3) 로 |
| [#114](https://github.com/JWDJM/point-infra/pull/114) · [#115](https://github.com/JWDJM/point-infra/pull/115) | 모니터링 스택 ArgoCD Application · Loki 버킷 · Pod Identity |
| [#195](https://github.com/JWDJM/point-infra/pull/195) · [#196](https://github.com/JWDJM/point-infra/pull/196) | RDS CloudWatch 패널 · 느린 쿼리 · 락 대기 로그 내보내기 |
| [#229](https://github.com/JWDJM/point-infra/pull/229) | Alertmanager Slack 웹훅 (Secrets Manager) |
| [#244](https://github.com/JWDJM/point-infra/pull/244) · [#286](https://github.com/JWDJM/point-infra/pull/286) · [#318](https://github.com/JWDJM/point-infra/pull/318) | 메인 대시보드 · p95/p99 전환 · 알람 표시 개선 |
| [#326](https://github.com/JWDJM/point-infra/pull/326) | 알람 감지 시간 단축 — 즉시 알람 추가 |
| [#360](https://github.com/JWDJM/point-infra/pull/360) | DB 세부 대시보드 — Hikari · RDS 부하 · DB 로그 |
| [#405](https://github.com/JWDJM/point-infra/pull/405) | ALB · WAF CloudWatch 알람 → Slack |
| [#410](https://github.com/JWDJM/point-infra/pull/410) | 모니터링 문서 · 알람 표 바로잡기 |
| [#451](https://github.com/JWDJM/point-infra/pull/451) | DR 로그 아카이브 — Cloud Logging sink → GCS |
| [#473](https://github.com/JWDJM/point-infra/pull/473) · [#476](https://github.com/JWDJM/point-infra/pull/476) · [#484](https://github.com/JWDJM/point-infra/pull/484) | 상세 대시보드(8줄) 구성 · 수정 |

## 아쉬운 점 · 다음에 한다면

- 서비스 사이를 이어 보는 **분산 추적(OpenTelemetry · Tempo)** 은 확장 여지만 남기고 구현하지 못함
- Grafana 가 공유 계정 — GitHub 조직 로그인(SSO)으로 사람별 권한을 나누는 것이 다음 과제
- 알람 기준값은 목표값에서 출발 — 운영 데이터로 다시 조정 필요
