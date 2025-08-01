```
version: "3.8"
services:
  easymemo-mongodb:
    image: mongo:4.4.18 #시놀로지에서 지원하는 마지막 버전
    container_name: easymemo-mongodb
    restart: unless-stopped
    environment:
      - MONGO_INITDB_ROOT_USERNAME=admin
      - MONGO_INITDB_ROOT_PASSWORD=비밀번호
      - MONGO_INITDB_DATABASE=easymemo
    networks:
      - easymemo-network
    ports:
      - "27017:27017"
    command: --bind_ip 0.0.0.0
    volumes:
      - /volume1/docker2/easymemo-mongodb/data:/data/db
      - /volume1/docker2/easymemo-mongodb/config:/data/configdb

networks:
  easymemo-network:
    external: true
```