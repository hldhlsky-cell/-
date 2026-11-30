# 13주차: GitOps와 모니터링

## 핵심

- Git이 원하는 상태의 기준이다. Argo CD가 Git과 클러스터를 비교해 맞춘다.
- `selfHeal`은 손으로 바꾼 것을 되돌리고, `prune`은 Git에서 지운 것을 클러스터에서도 지운다.
- Synced + Degraded는 "Git대로 배포했지만 Git 내용이 틀렸다"는 뜻일 수 있다.
- 되돌릴 때는 `rollout undo`가 아니라 `git revert`를 쓴다.

![GitOps](week13-gitops.png)

![배포 전략과 모니터링](week13-strategy.png)

## 관측 수단

| 종류 | 무엇 | 도구 |
|---|---|---|
| 메트릭 | 시간에 따른 숫자 | Prometheus |
| 로그 | 텍스트 기록 | Loki, ELK |
| 트레이스 | 요청의 여정 | Jaeger |

골든 시그널: 지연, 트래픽, 에러, 포화

## 실습 코드

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: guestbook
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/hldhlsky-cell/-.git
    targetRevision: main
    path: guestbook/k8s # YAML 적용
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true # Git에서 지우면 삭제
      selfHeal: true # 손으로 바꾸면 원복
```

## 실습 명령

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl port-forward svc/argocd-server -n argocd 8443:443
kubectl apply -f argocd-application.yaml
kubectl get application -n argocd
```

## 실습 결과

### Argo CD 설치

![Argo CD 설치](week13-00-argocd-install.png)

### Application YAML 들여쓰기 오류 (커밋 0916b8e → 6f682fb)

![Application YAML 들여쓰기 오류 (커밋 0916b8e → 6f682fb)](week13-01-indent.png)

### Synced인데 READY 0/1

![Synced인데 READY 0/1](week13-02-fail.png)

### selfHeal

![selfHeal](week13-03-selfheal.png)

### 수정본 검증

![수정본 검증](week13-04-fixed.png)

### CPU와 메모리

![CPU와 메모리](week13-05-top.png)
