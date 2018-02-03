# Projeto kotlin-http-client </br>

## Referências - libs </br>
1. [java-json.jar](http://www.java2s.com/Code/Jar/j/Downloadjavajsonjar.htm)
2. [gson-2.2.2.jar](http://www.java2s.com/Code/Jar/g/Downloadgson222jar.htm)

## Comparação dos projetos </br>
### Conversão JSON para ServiceType usando java-json.jar </br>
</br>
`fun getServices(json: String): List<ServiceType>{`
    `val list = mutableListOf<ServiceType>()`
    `var array = org.json.JSONArray(json)`
    `for (i in 0..array.length()-1)`
    `{`
        `val item = array.getJSONObject(i)`
        `val id = item.optInt("id")`
        `val name = item.optString("name")`
        `val value = item.optDouble("value")`
        `val service = ServiceType(id, name, value)`
        `list.add(service)`
    `}`
    `return list`
`}`
</br>
### Conversão JSON para ServiceType usando gson-2.2.2.jar </br>
</br>
`fun getServicesFromGSON(json: String): List<ServiceType>{`
    `val type = object: TypeToken<List<ServiceType>>(){}.type`
    `return Gson().fromJson<List<ServiceType>>(json, type)`
`}`
