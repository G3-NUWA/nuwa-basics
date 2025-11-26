# Spring Boot Demo Application

这是一个基础的Spring Boot应用程序，包含了常用的功能和最佳实践。

## 技术栈

- Java 17
- Spring Boot 3.2.0
- Maven
- Lombok

## 项目结构

```
src/
├── main/
│   ├── java/
│   │   └── com/example/demo/
│   │       ├── config/          # 配置类
│   │       ├── controller/      # 控制器层
│   │       ├── service/         # 服务层
│   │       ├── model/           # 实体类
│   │       ├── repository/      # 数据访问层
│   │       ├── exception/       # 异常处理
│   │       └── DemoApplication.java  # 应用主类
│   └── resources/
│       ├── application.properties    # 配置文件
│       └── application.yml          # 配置文件（YAML格式）
└── test/
    └── java/
        └── com/example/demo/    # 测试类
```

## 主要功能

1. **RESTful API**
   - `/api/hello` - 简单的问候接口
   - `/api/users` - 用户管理接口（CRUD操作）

2. **全局异常处理**
   - 统一的异常处理机制

3. **CORS配置**
   - 跨域资源共享配置

4. **Actuator监控**
   - `/actuator/health` - 健康检查
   - `/actuator/info` - 应用信息
   - `/actuator/metrics` - 应用指标

## 如何运行

### 使用Maven

```bash
# 编译项目
mvn clean install

# 运行应用
mvn spring-boot:run
```

### 使用Java

```bash
# 编译
mvn clean package

# 运行
java -jar target/demo-1.0.0.jar
```

## API示例

### 1. Hello接口

```bash
curl http://localhost:8080/api/hello
curl http://localhost:8080/api/hello?name=张三
```

### 2. 获取所有用户

```bash
curl http://localhost:8080/api/users
```

### 3. 获取单个用户

```bash
curl http://localhost:8080/api/users/1
```

### 4. 创建用户

```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"id":3,"username":"test","email":"test@example.com"}'
```

### 5. 删除用户

```bash
curl -X DELETE http://localhost:8080/api/users/1
```

## 配置说明

应用配置在 `application.properties` 或 `application.yml` 中：

- 服务器端口：8080
- 日志级别：INFO（应用层为DEBUG）
- Actuator端点：health, info, metrics

## 开发建议

1. 使用Lombok减少样板代码
2. 遵循RESTful API设计规范
3. 使用分层架构（Controller -> Service -> Repository）
4. 统一异常处理
5. 添加适当的日志记录

## 许可证

MIT License
