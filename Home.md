### `Installation`
```
git clone https://github.com/lxRbckl/Project-JA.git

cd Project-JA
echo -e '#!/bin/bash\n\nnode ./hook/pre-commit.js' > .git/hooks/pre-commit

cd .git/hooks
chmod +x pre-commit
```

### `Using Kubernetes`
```
apiVersion: v1
kind: Pod
metadata:
  name: ja
spec:
  containers:
    - name: ja
      image: lxrbckl/project-ja:latest
      env:
        - name: tokenopenai
          value: ""
        - name: tokendiscord
          value: ""
```