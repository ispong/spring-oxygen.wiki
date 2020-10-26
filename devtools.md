## spring-devtools

[官方文档](https://docs.spring.io/spring-boot/docs/current/reference/html/using-spring-boot.html#using-boot-devtools)

### 需求

1. 修改文件触发,自动启动项目
2. 修改配置文件,远程热部署
3. 远程调试

#### 修改文件触发,自动启动项目

- 修改idea 配置
shift+alt+s --> File | Settings | Build, Execution, Deployment | Compiler --> Build project automatically
Shift+Ctrl+Alt+/ --> Registry --> compiler.automake.allow.when.app.running

- 修改配置文件 `application-devtools.yml`


Note:
 2.3.3 有bug  
 无法使用触发文件
 additional-paths 只有配置src才会生效

### 修改配置文件,远程热部署

    developmentOnly 'org.springframework.boot:spring-boot-devtools'
     --> 
    implementation 'org.springframework.boot:spring-boot-devtools'