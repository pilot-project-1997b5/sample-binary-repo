# Sample Binary Repository

이 repository는 컴파일 과정 없이 미리 빌드된 바이너리만 업로드하는 예제입니다.

## 📋 사용 사례

- 외부에서 빌드된 바이너리를 배포하는 경우
- 타사 라이브러리나 도구를 배포하는 경우
- CI에서 컴파일 없이 아티팩트만 관리하는 경우

## 🏗️ 프로젝트 구조

```
sample-binary-repo/
├── .github/
│   └── workflows/
│       └── ci.yml          # CI workflow (upload만 수행)
└── binaries/
    └── app.bin            # 미리 빌드된 바이너리
```

## 🚀 CI/CD Workflow

이 프로젝트의 CI는 매우 간단합니다:

1. **Checkout**: 바이너리 파일 가져오기
2. **Validate**: 바이너리 존재 확인
3. **Upload to Artifacts**: GitHub Artifacts에 업로드
4. **Upload to Release** (tag push 시): GitHub Release에 자동 업로드

## 🔄 Reusable Workflows 사용

컴파일 과정이 없으므로 `upload-artifact` workflow만 사용:

```yaml
jobs:
  upload:
    uses: pilot-project-1997b5/yanmar-workflow/.github/workflows/upload-artifact.yml@main
    with:
      artifact-name: prebuilt-binary
      artifact-path: binaries/app.bin
      retention-days: 90
      upload-to-release: true
```

## 📦 Release 만들기

태그를 push하면 자동으로 Release가 생성됩니다:

```bash
git tag v1.0.0
git push origin v1.0.0
```

## 💡 실제 사용 시

실제 프로젝트에서는:

1. `binaries/app.bin`을 실제 바이너리 파일로 교체
2. 여러 플랫폼용 바이너리가 있다면 각각 업로드:

   ```
   binaries/
   ├── app-linux-x86_64
   ├── app-linux-arm64
   ├── app-macos-x86_64
   └── app-windows-x86_64.exe
   ```
