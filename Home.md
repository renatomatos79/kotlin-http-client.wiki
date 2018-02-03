# Projeto kotlin-http-client <br>

## Referências - libs <br>
1. [java-json.jar](http://www.java2s.com/Code/Jar/j/Downloadjavajsonjar.htm)
2. [gson-2.2.2.jar](http://www.java2s.com/Code/Jar/g/Downloadgson222jar.htm)

## Comparação dos métodos <br>
### Ativando o JSON-Server
```
json-server --watch db\db.json
```

[Youtube - Trabalhando com JSON Server](https://www.youtube.com/watch?v=BwzMrP6gZcw&index=9&list=PL4G9uRWxf6dZiH-sYqAvYSoZ7NqtNfL1T)

### JSON retornado pelo serviço http://localhost:3000/services
```
[
  {
    "id": 1,
    "name": "aluguel",
    "value": 100.25
  },
  {
    "id": 2,
    "name": "venda",
    "value": 500
  },
  {
    "id": 3,
    "name": "manutenção",
    "value": 125.99
  }
]
```

### Imports <br>
```
import com.google.gson.Gson
import com.google.gson.reflect.TypeToken
import java.net.URL
```

### Download JSON
```
fun downloadJSON(): String{
    return URL("http://localhost:3000/services").readText();
}
```

### Conversão JSON para ServiceType usando java-json.jar <br>
```
fun getServices(json: String): List<ServiceType>{
    val list = mutableListOf<ServiceType>()
    var array = org.json.JSONArray(json)
    for (i in 0..array.length()-1)
    {
        val item = array.getJSONObject(i)
        val id = item.optInt("id")
        val name = item.optString("name")
        val value = item.optDouble("value")
        val service = ServiceType(id, name, value)
        list.add(service)
    }
    return list
} 
```
### Conversão JSON para ServiceType usando gson-2.2.2.jar <br>
```
fun getServicesFromGSON(json: String): List<ServiceType>{ 
    val type = object: TypeToken<List<ServiceType>>(){}.type 
    return Gson().fromJson<List<ServiceType>>(json, type) 
} 
```