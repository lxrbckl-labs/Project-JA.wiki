### `Installation`
```bash
git clone https://github.com/lxRbckl/Project-JA.git

cd Project-JA

echo -e '#!/bin/bash\n\nnode ./hook/pre-commit.js' > .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```
*`What the following does; this installation for developer mode`*

---

### `Using Kubernetes`
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ja
spec:
  restartPolicy: Always
  containers:
    - name: ja
      image: lxrbckl/project-ja:latest
      env:
        - name: tokenopenai
          value: ''
        - name: tokendiscord
          value: ''
        - name: guildId
          value: '974210528958369863'
        - name: channelId
          value: '1061387142082863104'
        - name: applicationId
          value: '970221184065081374'
        - name: gptModel
          value: 'gpt-3.5-turbo'

```
*`What the following does`*

---

### [`Docker Hub`](https://hub.docker.com/r/lxrbckl/project-ja)