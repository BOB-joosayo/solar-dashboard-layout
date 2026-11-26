# 태양광 발전소 EMS 대시보드

태양광 발전소에서 SMP, REC 수익과 성능(PR, TPR), 인버터, PV 채널 상태를 한 화면에서 보는 대시보드입니다.  
자가소비형 화면만으로는 부족해진 전력판매 현장에 맞춰, 수익과 성능 저하 원인을 나누어 보이게 설계했습니다.

시연용 데이터 기준이며, 발전소명은 공개용으로 바꿨습니다.

**데모:** [https://bob-joosayo.github.io/solar-dashboard-layout/](https://bob-joosayo.github.io/solar-dashboard-layout/)

![대시보드 상단](docs/overview.png)

화면에는 발전소 운영현황, 환경과 탄소, SMP와 REC 누적 수익, PR과 TPR 성능, 인버터 변환효율, 발전량 추이, PV 채널 현황, 상태 히트맵이 들어 있습니다.  
수익은 시간대별 SMP와 REC 가중치를 15분 발전량에 곱해 쌓고, 성능은 날씨 영향과 온도 보정, 인버터 손실, 채널 이상을 서로 다른 위젯으로 나눠 원인을 좁혀 가게 했습니다.

| SMP, REC 수익 | PV 채널 현황 |
|---|---|
| ![수익](docs/profit.png) | ![PV 채널](docs/pv-channel.png) |

| 성능 추이 | 상태 히트맵 |
|---|---|
| ![성능 추이](docs/pr-trend.png) | ![상태 히트맵](docs/status-map.png) |

같은 발전소의 A4 분석 리포트는 [solar-report-html](https://github.com/BOB-joosayo/solar-report-html)에서 볼 수 있습니다.
