# 11주차: 설정과 상태 점검

## 핵심

- 이미지는 하나만 만들고 설정은 ConfigMap과 Secret으로 주입한다.
- 환경 변수는 컨테이너가 시작할 때 정해진다. ConfigMap을 고친 뒤 `rollout restart`가 필요하다.
- requests는 스케줄링 기준, limits는 상한이다. 메모리를 넘으면 OOMKilled, CPU를 넘으면 느려진다.

![설정과 프로브](week11-concept.png)

## 클러스터 없이 확인한 것

### 같은 코드, 다른 환경 변수

| APP_TITLE=로컬 방명록 A | APP_TITLE=로컬 방명록 B |
|---|---|
| ![before](week11-local-config-before.png) | ![after](week11-local-config-after.png) |

호스트 이름은 공개하지 않도록 `local-pc`로 바꿔 실행했다.

### base64는 누구나 되돌릴 수 있다
![base64](week11-local-base64.png)

`-n`을 빠뜨리면 줄바꿈까지 인코딩되어 다른 값이 된다.

### 살아 있는 것과 준비된 것은 다르다
![ready](week11-local-ready.png)

여기서는 Redis 서버가 아니라 파이썬 redis 라이브러리가 없어서 연결에 실패했다. 어느 경우든 앱은 같은 경로로 처리해 `/healthz`는 200, `/readyz`는 503이 된다.

### 설정값이 틀리면 시작하지 못한다
![port](week11-local-port.png)

쿠버네티스라면 CrashLoopBackOff가 되고, 원인은 `kubectl logs --previous`에서 볼 수 있다.

## 트러블슈팅 3단 루틴

![3단 루틴](week11-routine.png)

## 실습 코드

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: guestbook-config
data:
  APP_TITLE: "방명록 (k8s)"
  THEME_COLOR: "#16a34a"
  REDIS_HOST: "redis"
  REDIS_PORT: "6379"
---
# deployment.yaml의 컨테이너에 추가
envFrom:
  - configMapRef:
      name: guestbook-config
  - secretRef:
      name: guestbook-secret
livenessProbe:
  httpGet: {path: /healthz, port: 5000}
readinessProbe:
  httpGet: {path: /readyz, port: 5000}
```

## 실습 명령

```bash
kubectl apply -f k8s
kubectl get secret guestbook-secret -o jsonpath='{.data.REDIS_PASSWORD}' | base64 -d; echo
kubectl edit configmap guestbook-config && kubectl rollout restart deployment guestbook
kubectl scale deployment redis --replicas=0      # readiness 실패
kubectl scale deployment redis --replicas=1      # 복구
kubectl patch deployment guestbook -p '{"spec":{"template":{"spec":{"containers":[{"name":"web","livenessProbe":{"httpGet":{"path":"/devops","port":5000},"periodSeconds":5,"failureThreshold":2}}]}}}}'
kubectl apply -f k8s/deployment.yaml   # 원복
```

## 실습 결과

### 설정과 Redis 적용

![설정과 Redis 적용](week11-00-apply.png)

### Secret 읽기

![Secret 읽기](week11-01-secret.png)

### 설정만 변경

| 전 | 후 |
|---|---|
| ![전](week11-02-config-before.png) | ![후](week11-02-config-after.png) |

글은 Redis에 있어서 Pod가 바뀌어도 남았다.

![명령](week11-02-config.png)

### readiness 실패와 복구

![readiness 실패와 복구](week11-03-readiness.png)

### liveness 실패와 원복

![liveness 실패와 원복](week11-04-liveness.png)

## 코드를 읽고 알게 된 점

`app.py`는 시작할 때 한 번만 Redis에 연결한다. 앱이 Redis보다 먼저 뜨면 메모리 모드로 남아 `/readyz`가 계속 503이고, Redis가 나중에 떠도 저절로 회복되지 않는다. 이때는 `kubectl rollout restart deployment guestbook`이 필요하다. 13주차 수정본을 적용하다 실제로 겪었다([13주차](week13.md)).

## 남은 문제

빌드, 푸시, 배포를 매번 손으로 한다. 깨진 코드도 막지 못한다 → 12주차 CI