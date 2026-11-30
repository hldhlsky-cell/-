# 9주차: 쿠버네티스

## 핵심

- 컴포즈는 컴퓨터 1대 안에서 동작하고, 쿠버네티스는 여러 노드에 걸쳐 배치와 복구를 맡는다.
- 명령형은 "이렇게 해라", 선언형은 "이런 상태를 원한다"이다.
- 쿠버네티스는 관찰 → 비교 → 조치를 반복해 현재 상태를 원하는 상태에 맞춘다.

![조정 루프와 구조](week09-concept.png)

## 자가 치유

![자가 치유 비교](week09-selfheal.png)

되살아난 Pod는 이름이 다르다. 같은 Pod를 살린 것이 아니라 새로 만든 것이라서 안에 있던 데이터는 남지 않는다.

## 실습 명령

```bash
minikube start --driver=docker
kubectl get nodes
kubectl create deployment guestbook --image=ghcr.io/내아이디/guestbook:v1
kubectl get pods -w                          # 다른 터미널
kubectl delete pod -l app=guestbook
kubectl port-forward deployment/guestbook 8080:5000
```

## 실습 결과

### 노드 Ready (minikube)

![노드 Ready (minikube)](week09-01-nodes.png)

### Pod 삭제 후 자가 치유

![Pod 삭제 후 자가 치유](week09-02-selfheal.png)

### 쿠버네티스에서 실행한 방명록

![쿠버네티스에서 실행한 방명록](week09-03-browser.png)

## 선언형을 한 줄로

에어컨에 26도를 맞추면 알아서 켜지고 꺼지듯, 개수를 적어 두면 쿠버네티스가 계속 맞춘다.

## 남은 문제

Pod는 복구되지만 `port-forward` 연결은 끊긴다. 고정된 접속 경로가 필요하다 → 10주차 Service