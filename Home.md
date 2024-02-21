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
      - gptModel=gpt-3.5-turbo
      - guildId=974210528958369863
      - channelId=1061387142082863104
      - applicationId=970221184065081374
```
*`What the following does`*

---

### [`Docker Hub`](https://hub.docker.com/r/lxrbckl/project-ja)