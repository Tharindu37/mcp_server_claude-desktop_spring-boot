./mvnw spring-boot:run

./mvnw clean compile package

```
{
    "mcpServers": {
        "shopping-list-server": {
            "command": "java",
            "args":[
                "-jar",
                "/Users/ASUS/OneDrive/Desktop/mcp/mcp_shopping_list/target/mcp_shopping_list-0.0.1-SNAPSHOT.jar"
            ]
        }
    }
}
```

```
set JAVA_HOME=C:\Program Files\Java\jdk-23
set PATH=%JAVA_HOME%\bin;%PATH%
```

mvnw clean package -DskipTests
