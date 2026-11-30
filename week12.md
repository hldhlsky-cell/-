# 12주차: GitHub Actions

## 핵심

- CI는 코드를 합칠 때마다 자동으로 검사하고 빌드한다.
- Actions는 종료 코드로 판단한다. 0이면 ✓, 아니면 ✗이고 그 뒤 단계는 실행하지 않는다.
- CI 실패와 머지 차단은 별개다. 브랜치 보호를 켜야 머지가 막힌다.
- `latest`는 덮어써지므로 커밋 해시 태그로 추적한다.

![CI](week12-concept.png)

## 로컬에서 일부러 고장 내기

CI와 같은 종류의 검사를 PC에서 실행했다. 린트는 ruff 대신 pyflakes를 사용했다(수업에서 고른 F 규칙이 pyflakes 규칙이다).

### 정상
![pass](week12-local-pass.png)

### 1) 문법 오류
![syntax](week12-local-1-syntax.png)

### 2) 오타: 문법 검사는 통과, 린트가 발견
![lint](week12-local-2-lint.png)

### 3) /healthz 500: 린트는 통과, 테스트가 발견
![test](week12-local-3-test.png)

세 가지 고장을 각각 다른 검사가 잡았다. 하나만으로는 부족하다.

## 실습 코드

[app.py](guestbook_app.py), [test_app.py](guestbook_tests_test_app.py)

<details><summary>build.yml</summary>

```yaml
name: Build and Push Image

on:
  push:
    branches: [main]
    paths:
      - 'guestbook/**'
      - '.github/workflows/build.yml'
  pull_request:
    branches: [main]
  workflow_dispatch:

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository_owner }}/guestbook

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    defaults:
      run:
        working-directory: guestbook
    steps:
      - name: 소스 코드 가져오기
        uses: actions/checkout@v7
      - name: Python 준비
        uses: actions/setup-python@v7
        with:
          python-version: '3.12'
      - name: 코드 검사 (Lint)
        run: |
          pip install ruff
          ruff check . --select=E9,F
      - name: 앱 동작 테스트
        env:
          REDIS_HOST: ''
        run: |
          python -m pip install -r requirements.txt
          python -m unittest discover -s tests -v
      - name: QEMU 준비
        uses: docker/setup-qemu-action@v4
      - name: Buildx 준비
        uses: docker/setup-buildx-action@v4
      - name: ghcr.io 로그인
        if: github.event_name != 'pull_request' && github.ref == 'refs/heads/main'
        uses: docker/login-action@v4
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: 이미지 태그 결정
        id: meta
        uses: docker/metadata-action@v6
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix=,format=short
            type=raw,value=latest,enable={{is_default_branch}}
      - name: 빌드 & 푸시
        uses: docker/build-push-action@v7
        with:
          context: ./guestbook
          push: ${{ github.event_name != 'pull_request' && github.ref == 'refs/heads/main' }}
          tags: ${{ steps.meta.outputs.tags }}
          platforms: linux/amd64,linux/arm64
```
</details>

## GitHub에서의 실행 순서

```bash
git switch -c feature/ci-setup
git add .github guestbook/tests && git commit -m "CI 파이프라인 추가"
git push -u origin feature/ci-setup
gh pr create --fill && gh pr checks --watch
gh pr merge --squash --delete-branch
```

## 남은 문제

이미지는 자동으로 올라가지만 배포는 아직 `kubectl set image`로 한다 → 13주차 Argo CD