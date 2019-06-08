Get two test streams
```
curl -X POST http:/localhost:9999
```

Get labels

```
curl http:/localhost:9999/getLabels
```

addLabel
```
curl --header "Content-Type: application/json"   --request POST   --data '{"name":"new label test1", "color": "#000000", "type":"in", "regexp": "new_regexp"}' http://localhost:9999/addLabel
```