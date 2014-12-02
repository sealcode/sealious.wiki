##Dokument prometheus-config.json opisuje parametry funkcjonowania serwera.

Port pracy bazy danych mongo opisuje parametr "mongo_port":
```
        np. "mongo_port": 5005
```

Nazwę domenową lub adres IP serwera bazy danych mongo opisuje parametr "mongo_host":
```
        np. "mongo_host": "127.0.0.1",
```

Nazwę bazy danych mongo opisuje parametr "mongo_db_name":        
```
        np. "mongo_db_name": "myproject",
```

Warstwę bazy danych opisuje parametr "db_layer_config":        
```
        np. "db_layer_config":{
                "host": "localhost",
                "port": "7766"
        },
```
Gdzie pole "host" jest adresem IP lub nazwą domenową, a "port" portem na którym funkcjonuje warstwa bazodanowa.

Warstwę biznesową opisuje parametr "biz_layer_config":        
```
        np. "biz_layer_config":{
                "host": "localhost",
                "port": "7767"
        }
```
Gdzie pole "host" jest adresem IP lub nazwą domenową, a "port" portem na którym funkcjonuje warstwa biznesowa.