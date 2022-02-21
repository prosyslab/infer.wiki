### 개요
Ocaml 디버거를 Vscode와 연동하여 infer 실행에 붙이고자 할 때 준비해야 할 점들을 설명한다.

\* 만약 cli 디버거를 그대로 사용한다면 본 문서의 내용은 전혀 필요 없다. \
\* 굳이 Ocaml 디버거를 사용하지 않아도 infer는 디버깅을 위한 여러 도구를 제공한다. infer debug 및 infer analyze/run --debug 참조.

### Prerequisites 
- ocamlearlybird (opam install ocamlearlybird 및 vscode에서 ocamlearlybird extension 설치, https://github.com/hackwaly/ocamlearlybird)

### Steps
ocamlearlybird는 vscode와 Ocaml 디버거를 연동시켜 bp박기, 변수 보기 등을 할 수 있게 해 주지만, .bc파일에 대해서만 작동한다. infer의 기본 빌드는 .bc파일을 생성하지 않으므로 .bc파일을 생성하도록 수정할 필요가 있다.

1. infer/infer/src/Makefile의 .bc.exe, byte 타겟을 복붙/수정해서 .bc, byte_raw 타겟을 만든다.
\* ```$(MAKE) $(INFER_BIN_ALIASES)```은 infer에 대한 링크 파일들을 만드는 부분이라 제외해도 상관 없다.



```Makefile

.PHONY: $(INFER_BIN).bc.exe
$(INFER_BIN).bc.exe: $(SRC_BUILD_COMMON) $(MAKEFILE_LIST)
	$(QUIET)BYTE_MODE=true $(DUNE_BUILD) $(patsubst %.exe, %.bc.exe, $(INFER_CONFIG_TARGETS))


+ .PHONY: $(INFER_BIN).bc
+ $(INFER_BIN).bc: $(SRC_BUILD_COMMON) $(MAKEFILE_LIST)
+ 	$(QUIET)BYTE_MODE=true $(DUNE_BUILD) $(patsubst %.exe, %.bc, $(INFER_CONFIG_TARGETS))



.PHONY: byte
byte: $(INFER_BIN).bc.exe
	$(INSTALL_PROGRAM) -C $(INFER_BIN).bc.exe $(INFER_BIN)
ifeq ($(IS_FACEBOOK_TREE),yes)
	$(INSTALL_PROGRAM) -C $(INFER_CREATE_TRACEVIEW_LINKS_BIN).bc.exe $(INFER_CREATE_TRACEVIEW_LINKS_BIN)
endif
	$(MAKE) $(INFER_BIN_ALIASES)


+ .PHONY: byte_raw
+ byte_raw: $(INFER_BIN).bc
+ 	$(INSTALL_PROGRAM) -C $(INFER_BIN).bc $(INFER_BIN)
+ ifeq ($(IS_FACEBOOK_TREE),yes)
+ 	$(INSTALL_PROGRAM) -C $(INFER_CREATE_TRACEVIEW_LINKS_BIN).bc + $(INFER_CREATE_TRACEVIEW_LINKS_BIN)
+ endif


```

2. infer/infer/src/dune.in을 수정하여 modes에 byte를 추가한다.
https://dune.readthedocs.io/en/stable/dune-files.html#linking-modes 참조.
```ocaml
let infer_exe_stanza =
  Printf.sprintf
    {|(executable
 (name infer)
 (modes byte_complete exe byte)
 ...
```

4. infer/infer/src에서 make byte_raw를 실행한다. (최상위 폴더에서 infer 빌드를 한 번은 돌린 적이 있어야 한다.)
5. infer/infer/_build/default/src/c_stubs/dllCStubs_stubs.so를 (opam 설치 폴더)/.opam/4.12.0+flambda(또는 사용하고 있는 다른 스위치)/lib/stublibs에 복사한다.\
이제 infer/infer/bin/infer.bc가 정상적으로 실행되어야 한다.

6. vscode가 ocaml 환경 위에서 열려야 한다. 터미널에 
```
eval $(opam env)
code
```
를 쳐서 vscode를 열어 준다.

7. vscode에 아래 launch configuration을 추가한다.\
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "infer-test",
            "type": "ocamlearlybird",
            "request": "launch",
            "program": "${workspaceFolder}/infer/bin/infer.bc",
            "arguments": ["--jobs", "1", "--compilation-database", "compile_commands.json", "--pulse", "--debug",],  
            "stopOnEntry": true,
            "yieldSteps": 4096,
            "onlyDebugGlob": "<${workspaceFolder}/**/*>",
            "cwd": "(Target project directory)",
        }
    ]
}
```
cwd, arguments를 원하는 대로 수정하면 되나, arguments에 "--jobs 1" 이 없으면 디버거가 제대로 작동하지 않는다.


8. 해당 launch configuration을 실행하면 끝



