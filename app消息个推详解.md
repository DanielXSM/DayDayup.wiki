## 需要引入的jar 包
``` java  
<dependency>
            <groupId>com.gexin.platform</groupId>
            <artifactId>gexin-rp-sdk-http</artifactId>
            <version>4.0.1.17</version>
        </dependency>
        <dependency>
            <groupId>com.gexin.platform</groupId>
            <artifactId>gexin-rp-fastjson</artifactId>
            <version>1.0.0.1</version>
        </dependency>
        <dependency>
            <groupId>com.gexin.platform</groupId>
            <artifactId>gexin-rp-sdk-base</artifactId>
            <version>4.0.0.22</version>
        </dependency>
        <dependency>
            <groupId>com.gexin.platform</groupId>
            <artifactId>gexin-rp-sdk-template</artifactId>
            <version>4.0.0.16</version>
        </dependency>
```  
## 代码示例
``` java  
//发送push
    public static boolean sendPush(MessageInfo messageInfo){
        boolean flag = true;
        //获取用户设备号
        String deviceNo = messageInfo.getDeviceId();

        if(StringUtils.isNotBlank(deviceNo)){
            IGtPush push = new IGtPush(host, appKey, masterSecret);
            //转换成消息对象
            LinkTemplate template = linkTemplateDemo(messageInfo);
//            NotificationTemplate template = notificationTemplateDemo(messageInfo);

            //push时间和网络设置
            SingleMessage message = new SingleMessage();
            message.setOffline(true);
            // 离线有效时间，单位为毫秒，可选
            message.setOfflineExpireTime(24 * 3600 * 1000);
            message.setData(template);
            // 可选，1为wifi，0为不限制网络环境。根据手机处于的网络情况，决定是否下发
            message.setPushNetWorkType(0);

            //设备信息
            Target target = new Target();
            target.setAppId(appId);
            target.setClientId(deviceNo);
            IPushResult ret = null;
            try {
                ret = push.pushMessageToSingle(message, target);
            } catch (RequestException e) {
                e.printStackTrace();
                ret = push.pushMessageToSingle(message, target, e.getRequestId());
            }
            if (ret != null) {
                logger.info("消息发送结果："+ret.getResponse().get("result"));
            } else {
                flag = false;
                logger.info("消息发送异常：服务器响应异常");
            }
        }else {
            flag = false;
        }
        return flag;
    }

``` java  
/**
     * 设置消息的展示
     * @param messageInfo
     * @return
     */
    public static LinkTemplate linkTemplateDemo(MessageInfo messageInfo) {
        LinkTemplate template = new LinkTemplate();
        // 设置APPID与APPKEY
        template.setAppId(appId);
        template.setAppkey(appKey);

        Style0 style = new Style0();
        // 设置通知栏标题与内容
        style.setTitle(messageInfo.getTitle());
        style.setText(messageInfo.getNewsletter());
        // 配置通知栏图标
        style.setLogo("icon.png");
        // 配置通知栏网络图标
        style.setLogoUrl("");
        // 设置通知是否响铃，震动，或者可清除
        style.setRing(true);
        style.setVibrate(true);
        style.setClearable(true);
        template.setStyle(style);
        // 设置打开的网址地址
        template.setUrl("");
        return template;
    }

```