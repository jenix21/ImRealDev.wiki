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
