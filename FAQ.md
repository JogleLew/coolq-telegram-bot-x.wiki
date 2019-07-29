### Q：CTBX 的 Log 在哪里？

CTBX 的 Log 会单独存放在 `CoolQ_Root_Directory/app/top.jogle.ctbx/` 下，只有少部分关键 Log 会直接输出到 Coolq 来帮助用户解决问题。

注意请用 UTF-8 编码打开日志。

### Q：CTBX启动失败/配置文件错误

CTBX 的配置相对来说要简单很多，您可以按以下顺序检查自己的配置。

- 检查 Coolq 的 Log 有没有相关提示，比如权限问题、网络问题。**注意在 Windows 下开启 Shadowsocks-Windows 的全局模式是无法代理 Coolq 以及 CTBX 流量的，具体可以参考** [#16](https://github.com/JogleLew/coolq-telegram-bot-x/issues/16)。
- 检查 `CoolQ_Root_Directory/app/top.jogle.ctbx/` 下面有没有日志，如果没有请尝试给足权限。
- 检查 `CoolQ_Root_Directory/app/top.jogle.ctbx/config/` 下有没有 **config.json** 文件（而不是 config_example.json）。
- 检查 JSON 文件的语法，如果不确定写的是否正确这里提供一个在线验证的网站 [jsonformatter](https://jsonformatter.curiousconcept.com/) 或者 [菜鸟工具](https://c.runoob.com/front-end/53)
- 检查 CTBX 的日志文件，查看启动失败的原因（比如网络原因、权限问题等等）。

如果这几步走下来还是无法解决问题的话可以参考[提问指引](https://github.com/JogleLew/coolq-telegram-bot-x/wiki/%E6%8F%90%E9%97%AE%E6%8C%87%E5%BC%95)。

### Q：Bot 拿不到消息？/QQ->TG 正常但是 TG->QQ 无法转发？

这种问题一般出现在 TG 这边的 Bot 打开了 Privacy Mode，可以尝试 BotFather=>Group Privacy=>Turn off，另外请检查 Bot 是否有正常的发言权限。

**另外如果 bot 已经加入了 group，需要先 remove 后再加入才能使上述设置生效。**

### Q：为什么TG有些消息可以转发但是有的却不能，比如单图单文都可以转发但是图文一起无法转发？

请首先检查 Log 确认 ctbx 已经收到消息并且尝试发送，如果依旧不成功很可能是账号被腾讯限制，请尝试更换账号。

### Q：为什么 TG 的 stickers/photo 无法转发到 QQ？

目前只有 Coolq Pro 具有发图的能力，Coolq Air 不能发送图片，CTBX 在这里的逻辑还没有优化。

### Q：为什么 CTBX 又双叒叕崩了？

目前 CTBX 还是一个很不完善的项目，如果遇到这种问题非常欢迎您按照[提问指导](https://github.com/JogleLew/coolq-telegram-bot-x/wiki/%E6%8F%90%E9%97%AE%E6%8C%87%E5%BC%95)在 issue 中提出，我们会尽力解决。