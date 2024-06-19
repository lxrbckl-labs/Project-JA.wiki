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

      - guildId=
      - channelId=
      - applicationId=

x-global:
  pull: always
```
*`What the following does`*

---

### [`Docker Hub`](https://hub.docker.com/r/lxrbckl/project-ja)