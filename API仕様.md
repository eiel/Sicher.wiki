# siteの登録

POST /sites

```
curl -X POST 'http://localhost:8080/sites' -H 'Cookie: dev_appserver_login="test@example.com:False:185804764220139124118"' -d 'url=http://hoge.com'
```