Node를 사용하다보면 node버전을 여러개 사용할 필요가 있습니다. 이때 필요한 것은 무엇! 버전 관리 프로그램! 이를 위해 준비했습니다. Node Version Manager 줄여서 nvm입니다. 그것도 오픈소스! 이번 글에서 설치법과 간단한 사용법을 알아보겠습니다. OS는 Amazon linux 2를 기반으로 하겠습니다.

# 설치 방법

[https://github.com/nvm-sh/nvm](https://github.com/nvm-sh/nvm)은 공식 레포지토리이며 여기에 설치법이 친절하게 설명되어 있습니다. 우선 curl이나 wget이 필요합니다.

```bash
sudo yum install curl
```

그 다음 아래 명령어를 입력합시다.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
```

그리고 자신이 사용하는 쉘설정파일에 아래 스크립트를 붙여넣읍시다. 저는 bash를 사용하므로 ~/.bashrc에 추가하겠습니다.

```bash
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
```

이제 설정파일을 적용해줍시다.

```bash
source ~/.bashrc
```

그리고 nvm을 입력하고 아래와 같이 출력되면 설치가 성공한 겁니다.

```bash
Node Version Manager (v0.39.0)

Note: <version> refers to any version-like string nvm understands. This includes:
  - full or partial version numbers, starting with an optional "v" (0.10, v0.1.2, v1)
  - default (built-in) aliases: node, stable, unstable, iojs, system
  - custom aliases you define with `nvm alias foo`
```

# 삭제 방법

단지 ~/.nvm을 지우기만 하면 됩니다! 쉽죠?

```bash
Note:
  to remove, delete, or uninstall nvm - just remove the `$NVM_DIR` folder (usually `~/.nvm`)
```

# 사용법

Node를 사용하려면 Node를 설치해야겠죠? 설치법은 정말 쉽습니다.

```bash
nvm install 16.13.0
```

node버전을 바꾸고 싶다면 use명령어를 사용합시다.

```bash
nvm use 16.13.0
```

# 참고자료

[https://4eda.tistory.com/207](https://4eda.tistory.com/207)

[https://webdoli.tistory.com/57](https://webdoli.tistory.com/57)