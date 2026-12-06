# Codex Quota · 剩余额度与重置倒计时

查看 Codex 还剩多少额度、多久重置。优先显示 5 小时额度，没有该周期时按账号返回的周期显示。

![插件绘制示例](preview.png)

上图由插件绘制，显示内容仅作示例。

## 安装与使用

[下载安装包](https://github.com/1412105346-oss/flexbar-codex-quota/releases/latest/download/local.codex.quota.flexplugin)。在 Mac 上打开 FlexDesigner，从按键库导入下载的 .flexplugin 文件。

搜索「剩余额度」，拖到模型状态旁，建议宽度 640。数字表示剩余百分比，倒计时按分钟显示。约每分钟查询一次，轻触可刷新。

需要已登录且能返回额度的 Codex。插件调用 /Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex 查询账号限额，无需在插件填写密钥。若显示「暂无数据」，检查客户端安装位置、登录和网络。刚过重置时间可稍后再点。

保存配置并上传到 Flexbar，保持 FlexDesigner 运行。编辑器预览可能只显示静态图标。

## 组合为 Codex 面板

![按实际布局绘制的运行示例，额度和模型为示例值](device.png)

先装 [Codex Power](https://github.com/1412105346-oss/flexbar-codex-power/releases/latest) 和 [Codex Quota](https://github.com/1412105346-oss/flexbar-codex-quota/releases/latest)。在 FlexDesigner 中进入目标位置，用「文件 → 导入页面」选择 Codex.flexpage，检查打开应用、语音和发送键是否符合自己的快捷键，再保存并上传。按住说话需要本机语音输入支持，发送前请检查输入焦点。只想看状态也可以单独拖入按键。

适用于 macOS 12 及以上和 FlexDesigner 2.0.1 及以上。社区作品。

[在 FlexGate 下载配套 Codex 页面](https://flexgate.enilinx.com/home/page/detail/4c00b79eacf64d02b69d0361f56cf3d5)