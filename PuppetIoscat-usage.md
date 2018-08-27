# PuppetIoscat

## Supported IOS System Version

PuppetIoscat支持IOS版本有:

- IOS 8.0
- IOS 9.0
- IOS 10.0(可能没法完美越狱)



## Presupposition

1. 越狱

   - 使用手机连接电脑，并打开爱思助手

     ![一键越狱](https://github.com/linyimin-bupt/wechaty-puppet-ioscat/blob/master/docs/images/%E4%B8%80%E9%94%AE%E8%B6%8A%E7%8B%B1.png)

   - 选择刷机越狱

     ![刷机越狱](https://github.com/linyimin-bupt/wechaty-puppet-ioscat/blob/master/docs/images/%E5%88%B7%E6%9C%BA%E8%B6%8A%E7%8B%B1.png)

     

   - 选择相关版本越狱

     ![选择相关版本](https://github.com/linyimin-bupt/wechaty-puppet-ioscat/blob/master/docs/images/%E8%B6%8A%E7%8B%B1.png)

     之后根据提示完成越狱操作。

   - 使用越狱后安装的Cydia安装新版的设备精灵，并查看设备ID

     ![设备精灵](https://github.com/linyimin-bupt/wechaty-puppet-ioscat/blob/master/docs/images/%E8%AE%BE%E5%A4%87%E7%B2%BE%E7%81%B5.png)

     

2. 设备精灵

   获取KUDID,并将KUDID通过微信发送给我们,我们会将您的手机注册到我们的后台,完成相关绑定.最后给您返回一个token,作为登录使用.



## Get Started



 install wechaty and wechaty-puppet-ioscat packages

```shell
$ npm i wechaty@0.19.123 wechaty-puppet-ioscat --save
```



## A simple example

```typescript
import { Wechaty }      from 'wechaty'
 
const puppet  = new PuppetIoscat({
  token: '**********'
})
const wechaty = new Wechaty({ puppet })

wechaty
  .on('login', (user) => console.log(`login: ${user}`))
  .on('message', (message) => console.log(`message: ${message}`))
  .start()
```

 

token为我们给您返回的一个微信ID, 作为身份的识别.也可以在启动的时候使用`WECHATY_PUPPET_IOSCAT_TOKEN`作为环境变量传入.



## Development & Contributing

### Presupposition

- Docker: For we need to generate code based on the swagger yaml file

### Download code and Generate code

```shell
$ git clone https://github.com/linyimin-bupt/wechaty-puppet-ioscat.git
$ cd wechaty-puppet-ioscat
$ npm run generate
```

After that, everything will be ok. And you can contribute your code.

## Related Projects

- [Wechaty](https://github.com/Chatie/wechaty)  A Bot SDK for Wechat **Personal** Account,by Huan LI
- [Puppet](https://github.com/Chatie/wechaty-puppet) Abstract(Base) Class of Wechaty Puppet Framework, by Huan LI
- [PuppetWechat4u](https://github.com/chatie/wechaty-puppet-wechat4u) Web API via HTTP, by Huan LI
- [PuppetPuppeteer](https://github.com/chatie/wechaty-puppet-puppeteer) Web API via Browser, by Huan LI
- [PuppetPadchat](https://github.com/lijiarui/wechaty-puppet-padchat) iPad API via Protocol Server, by Rui LI
- [PuppetHostie](https://github.com/chatie/wechaty-puppet-hostie) gRPC Proxy via Chatie.io(PaaS - Puppets as a Service), by Huan LI
- [Puppet-mock](https://github.com/Chatie/wechaty-puppet-mock) Puppet Mocker & Starter for Wechaty,by Huan LI