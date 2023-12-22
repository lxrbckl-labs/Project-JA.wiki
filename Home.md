### `Applying Kubernetes`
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