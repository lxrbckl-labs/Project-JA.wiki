### `Docker Compose`
```yaml
version: '3.8'

services:
  ja:
    image: lxrbckl/project-ja:latest
    deploy:
      replicas: 1
    environment:
      - guildId=
      - gptModel=
      - channelId=
      - tokenopenai=
      - tokendiscord=
      - applicationId=
```
*`What the following does`*

---

### [`Docker Hub`](https://hub.docker.com/r/lxrbckl/project-ja)