## [Coding Style Guide](https://github.com/jenix21/rust_study/wiki/Coding-Style-Guide)
## visual studio code
### code completion
* [RustyCode](https://github.com/saviorisdead/RustyCode) extension 설치
  * rust source code 다운로드
  * racer 설치, RUST_SRC_PATH 환경 변수 설정
    * `cargo install racer`
  * rustfmt 설치
    * `cargo install rustfmt`
  * racer, rustfmt 설치 경로를 PATH 에 추가
    * `C:\Users\계정명\.cargo\bin`
  * `settings.json` 파일 설정
    * `C:\Users\계정명\.vscode`
    ```
{
    "rust.racerPath": "C:\Users\계정명\.cargo\bin",
    "rust.rustLangSrcPath": "C:\_devx\rust\src",
    "rust.rustfmtPath": "C:\Users\계정명\.cargo\bin",
    "rust.cargoPath": "C:\_lang\rust\bin",
    "rust.cargoHomePath": null,
    "rust.formatOnSave": false,
    "rust.checkOnSave": false,
    "rust.checkWith": "build"
}
```

### build & run
* 커멘드 팔레트 실행(Ctrl + shift + p) > `Tasks : Configure Task Runner` 선택
* `tasks.json` 파일이 열리고, 현재 프로젝트의 `.vscode` 디렉토리에 저장됨.
  ```
{
    "version": "0.1.0",
    "command": "cargo",
    "isShellCommand": true,
    "tasks": [
        {
            "taskName": "build",
            "isBuildCommand": true,
            "showOutput": "always",
            "problemMatcher": {
                "owner": "rust",
                "fileLocation": [
                    "relative",
                    "${workspaceRoot}"
                ],
                "pattern": {
                    "regexp": "^(.*):(\\d+):(\\d+):\\s+(\\d+):(\\d+)\\s+(warning|error):\\s+(.*)$",
                    "file": 1,
                    "line": 2,
                    "column": 3,
                    "endLine": 4,
                    "endColumn": 5,
                    "severity": 6,
                    "message": 7
                }
            }
        },
        {
            "taskName": "clean",
            "showOutput": "always"
        },
        {
            "taskName": "run",
            "showOutput": "always"
        },
        {
            "taskName": "test",
            "showOutput": "always",
            "isTestCommand": true,
            "problemMatcher": [
                {
                    "owner": "rust",
                    "fileLocation": [
                        "relative",
                        "${workspaceRoot}"
                    ],
                    "pattern": {
                        "regexp": "^(.*):(\\d+):(\\d+):\\s+(\\d+):(\\d+)\\s+(warning|error):\\s+(.*)$",
                        "file": 1,
                        "line": 2,
                        "column": 3,
                        "endLine": 4,
                        "endColumn": 5,
                        "severity": 6,
                        "message": 7
                    }
                },
                {
                    "owner": "rust",
                    "fileLocation": [
                        "relative",
                        "${workspaceRoot}"
                    ],
                    "severity": "error",
                    "pattern": {
                        "regexp": "^.*panicked\\s+at\\s+'(.*)',\\s+(.*):(\\d+)$",
                        "message": 1,
                        "file": 2,
                        "line": 3
                    }
                }
            ]
        }
    ]
 
}
```
* 단축키 지정 (Code – Preference – Keyboard Shortcuts)
```
[
    { "key": "ctrl+shift+r", "command": "workbench.action.tasks.runTask" }
]
```