```
version: '3.8'

services:
  backend:
    image: node:18.20.8 # 필요시 backend 이미지를 빌드하려면 build 옵션 사용
    container_name: easymemo-backend
    working_dir: /app
    volumes:
      - /volume1/docker2/easymemo-backend:/app
    ports:
      - 3007:3005
    command: sh -c "cd /app && npm install && node server.js"
    env_file:
      - /volume1/docker2/easymemo-backend/.env
    networks:
      - easymemo-network

networks:
  easymemo-network:
    external: true      # 이미 만든 네트워크 쓸 때 추가!
    name: easymemo-network
```