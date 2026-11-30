# 10주차: 배포와 서비스

## 핵심

- Deployment가 ReplicaSet을, ReplicaSet이 Pod를 관리한다. 직접 작성하는 것은 Deployment뿐이다.
- Service는 레이블로 Pod를 찾는다. Pod IP가 바뀌어도 같은 이름으로 접속된다.
- `apply`는 여러 번 실행해도 결과가 같다(멱등성).

![구조](week10-structure.png)

| 틀린 곳 | 결과 |
|---|---|
| matchLabels ≠ template.labels | apply 거부 |
| Service selector ≠ Pod 레이블 | 오류는 없지만 Endpoints가 비어 접속 불가 |

## 롤링 업데이트와 롤백

![롤링 업데이트](week10-rolling.png)

## 실습 코드

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: guestbook
spec:
  replicas: 2
  selector:
    matchLabels:
      app: guestbook
  template:
    metadata:
      labels:
        app: guestbook
    spec:
      containers:
        - name: web
          image: ghcr.io/내아이디/guestbook:v1
          ports:
            - containerPort: 5000
---
apiVersion: v1
kind: Service
metadata:
  name: guestbook
spec:
  type: NodePort
  selector:
    app: guestbook
  ports:
    - port: 80
      targetPort: 5000
      nodePort: 30080
```

## 실습 명령

```bash
kubectl apply -f k8s
kubectl scale deployment guestbook --replicas=5
kubectl run lb-check --rm -i --restart=Never --image=busybox:1.37 -- \
  sh -c 'for i in 1 2 3 4 5 6 7 8 9 10; do wget -q -T 3 -O- http://guestbook/healthz; echo; done'
kubectl set image deployment/guestbook web=ghcr.io/내아이디/guestbook:v2
kubectl rollout status deployment/guestbook
kubectl rollout history deployment/guestbook
kubectl rollout undo deployment/guestbook
```

## 실습 결과

### Deployment와 Service 적용

![Deployment와 Service 적용](week10-00-service.png)

### replicas 5

![replicas 5](week10-01-replicas5.png)

### 서로 다른 Pod가 응답

![서로 다른 Pod가 응답](week10-02-hostname.png)

### 롤링 업데이트

![롤링 업데이트](week10-03-rollout.png)

### v2 화면

![v2 화면](week10-04-v2.png)

### 롤백

![롤백](week10-05-rollback.png)

## 남은 문제

메모리 모드라 Pod마다 글이 다르다. 비밀번호를 YAML에 적을 수도 없다 → 11주차 Redis, Secret