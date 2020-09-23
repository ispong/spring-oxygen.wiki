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