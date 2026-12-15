# 정령의 유적

Unity · C# · 2D 액션 플랫포머

여섯 정령의 능력을 바꿔 지형을 통과하고, 공격 패턴에 맞춰 보스를 공략하는 게임입니다.

## 구현에서 고민한 점

이동과 능력 사용이 섞여도 조작을 예측할 수 있게 이동 코드를 따로 두었습니다. 챕터별 보스 로직은 캠페인 코드에 분리해, 이동 규칙 전체를 건드리지 않고 공격 패턴을 읽을 수 있게 했습니다.

## 코드 읽는 순서

[CampaignMotor.cs](Assets/Scripts/CampaignMotor.cs) → [CampaignBossClimax.cs](Assets/Campaign/CampaignBossClimax.cs). 이동 코드와 보스 공격 코드가 어디서 나뉘는지 보기 좋습니다.

## 구현 흐름

CampaignMotor에서 바람 능력의 충전 및 입력, 충돌과 착지 상태를 살펴보세요. 챕터별 적과 보스는 별도 캠페인 스크립트에서 처리합니다. 이동과 전투를 나눠 읽으면 특정 능력이 어느 레이어에 영향을 주는지 추적하기 쉽습니다.

## 실행·공개 범위

전체 플레이에 필요한 외부 아트·사운드는 빠져 있습니다. Unity 버전은 [ProjectVersion.txt](ProjectSettings/ProjectVersion.txt)를 참고하세요.

## 검증과 한계

외부 에셋 없이 전체 챕터를 플레이한 결과는 이 공개본에서 검증하지 않았습니다.

## 포트폴리오

[전체 프로젝트 목록](https://github.com/hws9093/project-portfolio)
