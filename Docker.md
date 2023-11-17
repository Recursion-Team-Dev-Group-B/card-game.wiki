# Dockerコンテナ、イメージ、ボリューム、キャッシュ全削除

### 全コンテナ削除
```
docker rm -vf $(docker ps -aq)
```

### 全イメージ削除
```
docker rmi -f $(docker images -aq)
```

### 全ボリューム削除
```
docker volume rm $(docker volume ls -q)
```

### キャッシュ削除
```
docker system prune -a
```