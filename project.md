# 프로젝트 발표: 방명록 배포

![파이프라인](overview-pipeline.png)

## 1. 결과 (30초)

| 쿠버네티스의 방명록 (Redis) | Pod 4개 정상 |
|---|---|
| ![방명록](week11-02-config-after.png) | ![Pod](week13-04-fixed.png) |

> 방명록을 minikube에 올리고, 설정은 ConfigMap과 Secret으로 분리했습니다. 글은 Redis에 저장해서 Pod가 바뀌어도 남습니다. 배포 설정은 Git에 두고 Argo CD가 맞춥니다.

## 2. 느낀 점 (2분): "Synced면 성공인 줄 알았다"

| 순서 | 내용 |
|---|---|
| 증상 | Argo CD는 Synced인데 방명록에 접속할 수 없고 Pod는 READY 0/1, RESTARTS가 계속 늘었다 |
| 확인 | `kubectl describe pod`의 Events: `10.244.x.x:5000 connection refused`. `kubectl logs`: `apache2 -D FOREGROUND` |
| 원인 | `fix image` 커밋(e42b12f)에서 이미지를 `gb-frontend:v5`로 바꿨는데, 이것은 Apache 앱이라 5000번과 `/healthz`가 없다. 프로브는 방명록 앱 기준이라 계속 실패했다 |
| 조치 | 프로브를 지우는 커밋(f241197)은 되돌렸고(f19b2f0), 방명록 이미지로 바로잡았다. Redis도 추가하니 이번엔 앱이 Redis보다 먼저 떠서 503 → `rollout restart` 후 4개 모두 READY 1/1 |
| 배운 점 | Synced는 "Git과 같다"이지 "잘 돌아간다"가 아니다. 프로브는 지울 대상이 아니라 문제를 알려 준 것이었다 |

![Synced인데 0/1](week13-02-fail.png)

### 시간이 남으면: 들여쓰기 하나

`destination`과 `syncPolicy`를 `spec` 밖에 써서 Application이 거부됐다(커밋 0916b8e → 6f682fb). YAML에서 들여쓰기는 모양이 아니라 의미다.

![들여쓰기](week13-01-indent.png)

## 다시 한다면

배포 전에 `kubectl apply --dry-run=server`로 검사하고, 이미지를 바꿀 때 포트와 프로브가 맞는지부터 확인하겠다.

<sub>수정본은 minikube에 직접 적용해 검증했습니다. 커밋은 2026-11-23 실습 기록이고, 화면은 2026-11-30에 같은 설정을 minikube에서 다시 실행한 결과입니다. 터미널 출력은 이미지로 옮겼고, 실행과 정리에 AI 도구를 사용했습니다.</sub>