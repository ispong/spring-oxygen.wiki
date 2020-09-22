There are a number of modules in spring-oxygen, here is a quick overview:

### ✅ [oxygen-freecode]()

- Fast generate java code

- Example

```yaml
oxygen:
  freecode:
    author: ispong
    version: 0.0.1
    table-prefix: leo_
    module-path: com.isxcode.leoday.module
```

```http request
GET http://localhost:8080/freecode/generate?tableName=leo_dogs
```

```text
📂 com
    📂 isxcode
        📂 leoday
            📂 module
                📂 dogs
                    📄 LeoDogsController
                    📄 LeoDogsEntity
                    📄 LeoDogsRepository
                    📄 LeoDogsService
```

### ✅ [oxygen-flysql]()

- Integrate spring jdbc rapid development

- Example

```java
import com.ispong.oxygen.flysql.pojo.enums.OrderType;
import org.springframework.stereotype.Repository;
import com.ispong.oxygen.flysql.core.Flysql;

import java.util.List;

@Repository
public class LeoDogsRepository {

    public List<LeoDogsEntity> customQuery() {

        return Flysql.select(LeoDogsEntity.class)
            .select("name", "age", "color")
            .eq("name", "alen")
            .between("age", 12, 20)
            .like("color", "red")
            .orderBy("userIndex", OrderType.DESC)
            .query();
    }
}
```

### ✅ [oxygen-wechatgo]()

- Integrate WeChat platform rapid development

- Example

- wechat callback url: `https://108516f880de.ngrok.io/wechatgo/wechatServer`

```yaml
oxygen:
  wechatgo:
    app-id: wx5ada926e5489824f
    app-secret: d49e9eaac5633e661ff207353a9c86b1
    token: custom_token
```

```java
import com.ispong.oxygen.wechatgo.handler.WechatgoEventHandler;
import com.ispong.oxygen.wechatgo.pojo.entity.WeChatEventBody;
import org.springframework.stereotype.Service;

@Service
class WechatService implements WechatgoEventHandler {

    @Override
    public void subscribeEvent(WeChatEventBody weChatEventBody) {
        // do subscribe
    }

    @Override
    public void unsubscribeEvent(WeChatEventBody weChatEventBody) {
        // do unsubscribe
    }
}
```