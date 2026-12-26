# VSCode Github

<br/>

* VS Code 내의 Github 계정   
Github의 계정이 복잡해져서 별도로 정리  

<br/>

---

## VSCode Github Accounts 
 
<br/>

!!! warning "VSCode Extesion Github/Github Series 인증"
    - **Git 기본 설정과 상관** 이 없으며, 주로 VSCode의 Extension Github Series **확장기능 인증** 사용 
    - VSCode의 [Source Control](vscode_github.md#vscode-souce-control) 과 **전혀 무관함** 

<br/>

* **VS Code Extension Github Account**    

| VS Code Extesion  | 역할 |  계정  |    OAuth 필요 | 독립가능 | 비고                                    | 
|------|------|----------------| ------|  :--------- | :------ | 
| **GitHub** | 기본 GitHub 인증 (Authentication) | ✅ 예  |  ✅ 예  |  ⚠️    | GitHub 확장과 인증을 공유 많음         |
| GitHub Repository | Remote Repository 탐색/수정/열기 | ✅ 예   | ✅ 예  |  ❌     | 주로 거의 사용 안함 |
| **GitHub Pull Requests** | Github PR, Issue 관리 | ✅ 예  | ✅ 예  |  ❌    | GitHub 인증을 사용하는 것이 일반적                |
| **GitHub Actions** | Actions 실행/로그 조회 | ✅ 예 | ✅ 예  |  ❌    | GitHub 인증을 사용하는 것이 일반적                |


!!! tip "OAuth 가 기본(default) Browser로  Login 인증"
    - Github 2개 계정을 각 지원이 안될 경우, 브라우저 기본설정을 변경해서 진행 
        - 2개의 Browser로 각 별도 인증 진행 
    - VS Code가 브라우저를 통해 인증을 진행   
    - 1개의 계정의 경우, 필요 없음 
    - 상위 이외 더 확장적 Github Extensions 존재 (Azure)  

<br/>

* **VSCode 의 Account**     
VS Code 의 Github 연결사항 확인   
![](./imgs/vscode_00.png)
![](./imgs/vscode_03.png) 

* Github Reposites 
아래부분 확인 
![](./imgs/vscode_04.png) 


!!! warning "Github Repositories" 
    - Has not used this account 
        - Source Control에서 문제 없으며, 기능은 거의 잘 안쓰여짐 


<br/>

---

### Default Browser

<br/>

!!! tip "기본 Browser로 변경"
    - Github 가 Window 의 기본 Browser로 인증하기 때문에 중요   
    - **Github 의 OAuth 인증**   
        - Github HTTPS 계정일 경우에도 필요       
      
<br/>




* **Window Browser 기본앱 변경** 
    1. 설정(Settings) 열기
    2. 앱(Apps) → 기본 앱(Default apps)
    3. 검색창에 브라우저 이름 입력   
        * Edge
        * Chrome
![](./imgs/win11_01.png)

* **단축 키 Default Chrome 변경**    
    * 단축 키  
        Win + R : 실행 
```
ms-settings:defaultapps
```
![](./imgs/win11_02.png)
![](./imgs/win11_00.png)

<br/>




<br/>

---

### Github Management 

<br/>

!!! tip "Github Copiolot"
    - **VSCode Github 이지 Git 설정이 아님 (Git 설정은 별도임)**   
    - 다른 계정허용 가능   

<br/>

* **VS Code 내의 Github**    

| 항목 | 역할 |  여러 계정 중 선택  |
|------|------|:-------------------------:|
| **GitHub** | 기본 GitHub 인증 (Authentication) | ✅ 예  |
| **GitHub Repository** | 저장소 탐색 | ✅ 예   |
| **GitHub Pull Requests** | PR, Issue 관리 | ✅ 예  |
| **GitHub Actions** | Actions 실행 및 로그 조회 | ✅ 예 |


       
<br/>

---


## Github Mutiple Accounts 

<br/>

* **VS Code 내의 Github**    

| 항목 | 역할 |  여러 계정 중 선택  |
|------|------|:-------------------------:|
| **GitHub** | 기본 GitHub 인증 (Authentication) | ✅ 예  |
| **GitHub Repository** | 저장소 탐색 | ✅ 예   |
| **GitHub Pull Requests** | PR, Issue 관리 | ✅ 예  |
| **GitHub Actions** | Actions 실행 및 로그 조회 | ✅ 예 |


<br/>

---

### Add Github Account

<br/>

* **Github Account-> Multiple Account**     
    * **Manage Extension Account Preference** 개별 로그인 
![](./imgs/vscode_ex_github_02.png)
    * **각 Github 계정의 VS Code 의 Github 기능 선택** 
![](./imgs/vscode_ex_github_03.png)
    *  **new account (Github 계정) 추가 가능** 
![](./imgs/vscode_ex_github_06.png)


<br/>

### Check-A Github Accounts 

<br/>

!!! tip "Check GitHub Accounts"
    - VSCode 계정 
    - **Manage Extension Accounts Preference** 
    - **Manage Truested Extension**   

<br/>


* **Github Account-> Multiple Account 확인**          
    * **Manage Extension Accounts Preference** 
    *  각 Github로 **Manage Truested Extension** 확인 가능 
![](./imgs/vscode_ex_github_04.png)
    * **각 Github Extension  로그인 확인 (옵션:로그인 변경 및 로그인 추가)**   
![](./imgs/vscode_ex_github_06.png)

<br/>

---

### Check-B Github Accounts 

<br/>

!!! tip "Check GitHub Accounts"
    - 아래와 같이 Sign Out 통해 쉽게 각 인증되어진 Github Extension 확인 가능 
    - **비효율적이며, 상위 권장** 


* **Check Github Account-> Sing Out**     
    * **Manage Extension Account Preference** 확인 가능 
    * Github Account-> Sign Out 확인 가능 
![](./imgs/vscode_01.png)
    * **Sign Out하면 사용중이었던 Github 계정확인**
![](./imgs/vscode_02.png)


<br/>

---







## Codex / Claude Code

<br/>

* **설치·로그인** → [Codex](index.md#codex) · [Claude Code](index.md#claude-code)
* **로컬 작업 / Remote Control** → 작업 중 PC 켜 두기
* **PC 종료 후 작업 계속** → 아래 Cloud 절차로 시작
* Cloud에서 사용할 코드 → GitHub에 올라간 브랜치 기준

### Codex Cloud에서 GitHub 저장소 사용

<br/>

**필요 조건** → Cloud를 지원하는 ChatGPT 플랜 및 워크스페이스

1. ChatGPT 웹이나 데스크톱에서 **Work in → Cloud** 선택
2. **Select environment** 메뉴에서 저장소가 연결된 환경 선택
    - 첫 연결 시 **Create environment** 선택
    - GitHub 계정 연결 후 작업할 저장소 선택
    - **Publish** 버튼 선택
3. 작업할 브랜치와 요청을 입력해 제출

[Codex Cloud 시작](https://learn.chatgpt.com/docs/cloud) · [ChatGPT 플랜별 이용 조건](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)

### Claude Code에서 GitHub 저장소 사용

<br/>

**필요 조건** → Claude Pro / Max / Ultra / Team 또는 Claude Code 권한이 있는 Enterprise

!!! warning "Claude Cloud는 작업 브랜치를 자동 푸시"
    - 이 저장소 문서 수정 → [로컬 Claude Code](index.md#claude-code) 사용

1. [claude.ai/code](https://claude.ai/code)에서 Claude 계정으로 로그인
2. GitHub 계정 연결
    - 비공개 저장소는 Claude GitHub App을 설치하고 접근 권한 승인
    - Team / Enterprise는 조직의 GitHub 커넥터 활성화 필요
3. 작업할 저장소와 브랜치 선택
4. 작업 내용 제출

[Claude Code Cloud 및 GitHub 연결](https://code.claude.com/docs/en/web-quickstart)

### PC를 끈 뒤 결과 확인

<br/>

1. Cloud 작업이 시작됐는지 확인
2. PC 종료
3. 같은 계정과 워크스페이스에서 작업 열기
    - Codex → ChatGPT 웹 / 모바일 앱의 Codex
    - Claude → [Claude 웹](https://claude.ai/code) / 모바일 앱의 **Code** 탭
4. 변경 내용과 테스트 결과 확인

<a id="application"></a>
<a id="application-codexclaude"></a>

### GitHub 앱 권한 확인

<br/>

* GitHub → **Settings → Applications** → [연결된 앱 권한 확인](https://docs.github.com/en/apps/using-github-apps/reviewing-and-revoking-authorization-of-github-apps#reviewing-your-authorized-github-apps)

<br/>

![GitHub Applications의 설치된 앱 목록에 표시된 ChatGPT Codex Connector와 Claude](./imgs/github_setting_application_00.png)

<br/>

---

### Continue(Ollama)   

<br/>

* VS Code → Continue 확장 → Ollama 모델 연결. [Continue 설정](index.md#continue)

**솔직히 크게 권장하지 않으며, Ollama를 그냥 직접 내부 통신으로 하는 것이 더 낫은듯하다.**   
이유는 Nsight 와 충돌 뿐만 아니라, 다른 VS Code Extension 과 말썽이 나에게 발생하기 때문이다.   

<br>

* **권장사항** 

아래처럼 직접 Python 기반으로 간단히 Ollama을 연결해서 구축해서 사용하는게 왠지 더 편하다.  

| Item | Current value |
|---|---|
| Runtime | Ollama |
| Default endpoint | `http://127.0.0.1:11434` |
| Default model | `deepseek-r1:7b` |

<br/>

---


## VSCode Souce Control 

<br/>

VSCode 가 업데이트 되면서 좀 더 안 좋아졌는데, 그래도 무료로 사용가능한 Git history 와 Control 기능이 좋은 기능이다.    
이전에는 Remote 영역이 별도로 분리되어서 보였는데, 그게 없어진게 아쉽다.  

<br/>


!!! warning "VSCode Github 와 Source Control"     
    *  **Git의 기본기능 과 VS Code Extesion Github 인증는 별개로 동작**          
    *  [VS Code Extension - Github 인증](./vscode_github.md#vscode-github-account) 


!!! tip "Git 설정 및 확인" 
    - [Git Setup](git_setup_default.md#setup-git)  
        - [Git Local 설정확인 ](git_setup_project.md#check-git-local)            
        - [Git Remote 설정확인 ](git_setup_project.md#check-git-remote)  

!!! tip "VS Code - Git Graph"    
    - [VSCode Extension-Git Graph](index.md#git-graph)   


<br/>

* VSCode Source Control Manaul      
    https://code.visualstudio.com/docs/sourcecontrol/quickstart 

<br/>

* **TEST SSH-GIT** 
```
 ssh -T git@github.com
Hi JeonghunLee! You've successfully authenticated, but GitHub does not provide shell access.
```

<br/>

----

### GUI Souce Control 

<br/>

!!! tip "Git Graph / history"
    - [Git Graph](index.md#git-graph)    
    - 같이 사용하기 Git History 역시 


* **VS Code - Source Control** 
![VSCode Source Control](./imgs/vscode_sc_00.png)

이전에는 Remote 기능이 있어서, 별도로 같이 동시에 볼수 있었으나, 현재 삭제되고, 아래와 같이 확인만 가능  

<br/>

* **Souce Control -> Repositories** : Remote 정보 확인 (각 이름으로 파악)   
    * **orgin/main** : remote  
    * **main** : local  
![VSCode Source Control](./imgs/vscode_sc_01.png)

<br/>

* **Souce Control -> Graph** : Remote 정보 확인 (각 이름으로 파악)   
    * **auto** : 좀 가끔마다 혼동이 되므로, 명확하게 확인하기 위해, 아래와 같이 선택하여 확인 가능  
    * **orgin/main** : remote  
    * **main** : local  
![VSCode Source Control](./imgs/vscode_sc_02.png)

<br>

Go To [Git Graph](index.md#git-graph)

<br/>

---