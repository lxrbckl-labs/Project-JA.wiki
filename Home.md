### `Installation`
```bash
git clone https://github.com/lxRbckl/Project-JA.git

cd Project-JA

echo -e '#!/bin/bash\n\nnode ./hook/pre-commit.js' > .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```
*`What the following does; this installation for developer mode`*

---

### `Docker Compose`
```yaml
version: '3.8'

services:
  ja:
    image: lxrbckl/project-ja:latest
    deploy:
      replicas: 1
    environment:
      - tokenopenai=
      - tokendiscord=
      - gptModel=
      - guildId=
      - channelId=
      - applicationId=
```
*`What the following does`*

---

### [`Docker Hub`](https://hub.docker.com/r/lxrbckl/project-ja)