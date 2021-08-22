prologue

회사 프로젝트/개인 프로젝트를 진행함에 있어 github 계정을 달리해서 각 계정마다 ssh 키가 다른경우 설정을 해줘야 한다.

- 우선 키등록을 위해 키를 생성하자
  
  ```$ ssh-keygen -t ed25519 -C "your_email@example.com"```
- 백그라운드에서 ssh-agent 실행  
  ```eval "$(ssh-agent -s)"```
- ~/.ssh/config 실행(없는 경우 만들어주자)  
  ```open ~/.ssh/config``` 
- 코드 수정및 저장
  ```
  Host devgenoyun # git.com 대신 쓸 이름으로 devgenoyun
  HostName github.com
  AddKeysToAgent yes # comment 가능
  User git
  IdentityFile ~/.ssh/id_ed25519_1 # 자신이 생성한 ssh key 파일 위치
  ```
- ssh-agent 에 추가  
  ```
  ssh-add -K ~/.ssh/id_ed25519_1
  ```
- ssh 키를 깃헙에 등록하고 해당 로컬 프로젝트로 가서 config 수정  
  ```
  git config --edit
  # 아래와 같이 ssh config 에서 github.com 대신 사용할 이름의로 정의된 이름으로 수정
  # git@github.com-fighters/hamkke.git > git@devgenoyun:k-fighters/hamkke.git
  [remote "origin"]
        url = git@devgenoyun:k-fighters/hamkke.git
        fetch = +refs/heads/*:refs/remotes/origin/*
  ```

___
ref  
  - [1](https://gist.github.com/jexchan/2351996)
  - [2](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)