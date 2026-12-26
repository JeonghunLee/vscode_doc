# Setup GIT Default

<br/>


* **Github 복수 계정을 위해서 설명**    
Go To [Github Multiple Accounts](./vscode_github.md#github-mutiple-accounts)      

<br/>

* **Github Multiple Accounts 테스트 결론**     
    1. HTTPS 1개 설정 : 개인 설정   
    2. SSH 1개 설정 : 공용 설정   
        - **SSH 2개 설정 : 미권장**  

!!! success "VSCode Source Control"
    - Git 설정은 오직 [VSCode Source Control](./vscode_github.md#vscode-souce-control) 만 연관  
    - **[VS Code Extesion Github](vscode_github.md#vscode-github-account) 다른 부분과는 연관이 없음**  

<br/>

---

## Setup GIT

<br/>


 아래와 같이 HTTPS or SSH로 Git을 설정을하는데, 주로 SSH로 진행을 많이 한다. 

<br/>

* **Git User default 설정**   
모든 곳에 기본설정 우선순위이며 default 설정    
local -> **global** -> system      
```
git config --global user.name "이름"
git config --global user.email "이메일"
```

<br/>
<br/>




* **Git SSH Program/설정파일 설정**    
SSH 가 제대로 동작되지 않을 경우 , Window에서 강제설정     
```
git config --local core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe -F C:/Users/LeeJeongHun/.ssh/config"
```

<br/>

* **Git Global 확인**    
user.name  
user.email  
core.sshcommand  
```
git config --global --list
```

아래 [설정 확인](#git-config) 


<br/>


* Git User Local 
**local** -> global -> system      
이 Respository에만 설정 좋으며, 가장 우선순위가 높다.  
```
git config --local user.name "xxxx" 
git config --local user.email "xxxxx"  
```

* Git User system (비권장)   
local -> global -> **system**   
```
git config --system user.name "이름"
git config --system user.email "이메일"

# 실제 적용 파일 경로와 값 확인
git config --system --show-origin --list

# 해제
git config --system --unset user.name
git config --system --unset user.email
```

<br/>

---

### Git Config

<br/>

* **Git 설정 확인**   
```
cat ~\.gitconfig   
```

<br/>

* **GIT 설정 추가**         
    * lfs : 대용량 즉 mp4 나 대용량 방식의 파일 및 Binary 저장을 위해서 설정 **(default)** 
    * core: 옵션 주로 Window 기반 (option)
    * init : 기본 branch  **(default)**   
e.g. A
```
[user]
        email = xxx@xxxx
        name = xxxxx

[core]
    autocrlf = true
    editor = code --wait

[filter "lfs"]
        process = git-lfs filter-process
        required = true
        clean = git-lfs clean -- %f
        smudge = git-lfs smudge -- %f
```
e.g. B
```
[filter "lfs"]
        clean = git-lfs clean -- %f
        smudge = git-lfs smudge -- %f
        process = git-lfs filter-process
        required = true
[user]
        name = xxxx
        email = xxx@xxxx
[init]
        defaultBranch = main
```

<br/>
<br/>

* **Check Git lfs version**
```
git lfs version
```
e.g. 
```
git-lfs/3.7.1 (GitHub; windows amd64; go 1.25.1; git b84b3384)
```

!!! tips "LFS:"
    100mb가 넘으면, git에저장되지 않음 

<br/>

---

### Git HTTPS  

<br/>

* **HTTPS기반 Git 동작 Flow**
```
Git → Git Credential Manager → OAuth 토큰 → GitHub
```
<br/>

!!! tips "HTTPS - (PAT, Personal Access Token):"
    브라우저 로그인 없이, GitHub 계정 설정에서 발급받은 토큰(Token) 비밀번호 대신 입력하여 인증

!!! tips "HTTPS - 자격 증명 관리자 (Credential Manager)"
    Windows Git Credential Manager(credential.helper = manager)를 사용하는 경우,    
    최초 한 번만 브라우저 연동 창이 뜨며, 이후에는 시스템이 자격 증명을 안전하게 캐싱하므로 
    평소에는 브라우저를 사용안함  

<br/>

### Git SSH 

<br/>

* **SSH 기반의 Git 동작 Flow** 
Key 생성 후 등록은 아래 참조
```
Git → SSH 클라이언트 → 개인키(~/.ssh/) → GitHub (공개키 등록) 
```

Go To [Setup SSH](#setup-ssh)

<br/>

---

## Setup SSH 

<br/>

!!! tip "SSH Key 1개 생성하며, 1계정 사용"
    - RSA 보다는 기본적은 ed25519



* STEP.1 **SSH Key 생성 및 확인**  
```
cd ~/.ssh 
ssh-keygen -t ed25519 -C "xxxx@gmail.com"
```

    * 1개의 계정으로 사용하기 권장 
**~/.ssh/config** 가 별도로 필요 없음
```
ls 

-a----      2025-11-24   오후 3:41            411 id_ed25519                                                                  
-a----      2025-11-24   오후 3:41            100 id_ed25519.pub
-a----      2025-11-24   오후 4:14            831 known_hosts 
-a----      2025-11-24   오후 4:14             93 known_hosts.old 
```

<br/>

* STEP.2 **Github 사이트 SSH Key 등록**         
Settings → **SSH and GPG keys** → New SSH key       
**id_ed25519.pub**  Key 등록하며 Key 내용은 노출되지 않고 SHA256 Hash로 표시     
![](./imgs/github_setting_ssh_00.png)   
https://github.com/settings/keys

<br/>

* STEP.3  **Git User Global Setup 재확인**   
모든 곳에 기본설정  local -> **global** -> system      
```
git config --global user.name "이름"
git config --global user.email "이메일"
git config --global --list
```
```
cat ~\.gitconfig   
```

* STEP.4 **SSH TEST** 

```
ssh -T git@github.com
```

<br/>

---

### SSH Multi Accounts  

<br/>

!!! tip "SSH Key 2개 생성 "
    - RSA 보다는 기본적은 ed25519

!!! warning "**SSH Multi Accounts** 미권장"
    - [Github Action 미동작](./git_setup_default.md#ssh-config-a)
    - 1개의 SSH로 그냥 사용하길 권장   
    - Github 계정 2개 
        - Github 계정 1개 SSH  권장  
        - Github 계정 1개 HTTPS 권장 

<br/>      

[Github Multiple Accounts](./vscode_github.md#github-mutiple-accounts)   

[Setup SSH - STEP.2 동작과 동일](git_setup_default.md#setup-ssh)  

* Key A 생성 
```
cd ~/.ssh 
ssh-keygen -t ed25519 -C "your_personal@email.com" -f ~/.ssh/id_ed25519_company
~/.ssh/id_ed25519_company
~/.ssh/id_ed25519_company.pub
```

<br/>

* Key B 생성   
```
cd ~/.ssh 
ssh-keygen -t ed25519 -C "your_personal@email.com" -f ~/.ssh/id_ed25519_personal
~/.ssh/id_ed25519_personal
~/.ssh/id_ed25519_personal.pub
```
<br/>

---




#### SSH Config A    

<br/>

기본적으로 SSH Config 존재하지 않으며, 2개의 설정할 경우 별도로 생성   
**Github Action 동작이 안됨** 

<br/>

!!! tip ".ssh/config"
    - 2개 이상 설정할 경우에만 필요  
    - 그전에는 기본적으로 없음   

<br/>

* **~/.ssh/config**   
문제: Github Action 동작이 안됨 
```
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal

Host github-company
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_company
```

!!! warning "Github Action 동작안됨"
    - 상위처럼 2개로 완벽히 나누면 안됨 
    - **Remote는 동작이 되어지나, VS Extesion 이 동작이 안되는 것임**   

<br/>

---

#### SSH Config B    

<br/>

기본적으로 SSH Config 존재하지 않으며, 2개의 설정할 경우 별도로 생성  
**1개의 SSH 로 사용하는 것은 권장** 

<br/>

* **~/.ssh/config 변경**         
문제는 없으나, 개인을 HTTPS로 사용하는게 낫을 듯 싶음  
```
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal

Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_company
    IdentitiesOnly yes
```

!!! warning "Host github.com default 설정"
    - 1개의 Git만 허용하는 듯 하며 default 사용해야함  
    - VS Code Extesion 상위 Host github.com으로만 인식하는 듯    


<br/>

* **ssh/config 설정**      
기본적으로 .ssh/config 가 설정이 안되므로 아래와 같이 강제설정    
**git config --local core.sshCommand 설정필요**     
```
git config --local core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe -F C:/Users/LeeJeongHun/.ssh/config"
```

<br/>

* **VSCode - Remote Exploer**          
SSH 설정 과 Remote 쉽게 확인가능  
![](./imgs/vscode_remote_00.png)   

<br/>

---

#### SSH Config C

<br/>

기본적으로 SSH Config 존재하지 않으며, 2개의 설정할 경우 별도로 생성  


<br/>

* **~/.ssh/config 변경**         
문제는 없으나, 개인을 HTTPS로 사용하는게 낫을 듯 싶음  
```
Host github-dyne
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal
    IdentitiesOnly yes

Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_company
    IdentitiesOnly yes
```

!!! warning "Host github.com default 설정"
    - 1개의 Git만 허용하는 듯 하며 default 사용해야함  
    - VS Code Extesion 상위 Host github.com으로만 인식하는 듯    


<br/>

* **ssh/config 설정**      
기본적으로 .ssh/config 가 설정이 안되므로 아래와 같이 강제설정    
**git config --local core.sshCommand 설정필요**     
```
git config --local core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe -F C:/Users/LeeJeongHun/.ssh/config"
```

<br/>

* **VSCode - Remote Exploer**          
SSH 설정 과 Remote 쉽게 확인가능  
![](./imgs/vscode_remote_00.png)   

<br/>

---

### SSH TEST GIT

<br/>

* SSH GIT TEST 
상위 ~/.ssh/config 에서 정의한 Host 이름으로 테스트    
문제는 git clone 할때 도 아래의이름으로 분리해서 해야함   
```
ssh -T git@github.com
Hi JeonghunLee! You've successfully authenticated, but GitHub does not provide shell access.
```
```
ssh -T git@github-dyne
Hi Jeonghun-DYNE! You've successfully authenticated, but GitHub does not provide shell access.
```

!!! warning "git clone/git 설정"
    - 기존이 전부 git@github.com 이므로, 전부 변경해서 써야 함  
    - Remote의 설정(remote.origin.url) 역시 전부 변경해야함     

<br/>

---

### SSH DEBUG GIT

<br/>


* GIT의 SSH 사용 DEBUG 
아래의 실행 Command를 일일히 다 Debug로 표시    
```
$env:GIT_TRACE = "1"
$env:GIT_SSH_COMMAND = "ssh -vvv"
git ls-remote git@github.com:Jeonghun-DYNE/Mono-Distortion-Vector-Depth.git
```

<br/>

* SSH 설정 
```
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

<br/>

!!! tip "git clone"
    - GIT SSH TEST 는 잘되지만, Git clone이 안되는 경우가 간혹 발생 
    - 이유: C:/SPB 에 별도의 SSH가 생겨서 발생 
        - Window 의 기본 C:\Windows\System32\OpenSSH\ssh.exe
        - 상위 별도 생성되어 문제 발생  

<br/>

* Cadence 의 Orcad 설치할 경우  
![](./imgs/github_setting_ssh_01.png)

<br/>

---


## Setup HTTPS 

<br/>

* HTTPS 기본구조 
```
Git → Git Credential Manager → OAuth 토큰 → GitHub
```

<br/>

!!! tip "Browser 인증"
    - VSCode에서 HTTPS 인증할 경우, 기본 Browser로 Github 로그인하여 인증을 진행   
    - Git Credential Manager 의 경우, **Browser로 인증**       
    - Browser를 2개 이상 사용할 경우, 아래와 같이 기본 Browser 설정변경  
        - [Browser 기본앱 변경](./vscode_github.md#default-browser)   


![](./imgs/github_setting_https_02.png)  
https://github.com/settings/security

<br/>

---

### GCM

<br/>

Go To [Default Browser](./vscode_github.md#default-browser)     

<br/>  

* **Credential**  
PAT/SSH Key/OAuth 
![](./imgs/github_setting_https_01.png)  
https://github.com/settings/credentials 

<br/>

**Credential -> OAuth -> GCM: Git Credential Manager**  
![](./imgs/github_setting_https_00.png)  
https://github.com/settings/applications 

<br/>

* **GCM Log Out**      
계정이 다를 경우, 다시 Browser 기반으로 다시 인증 
```
git credential-manager github logout "JeonghunLee"
```

<br/>
