# 内嵌谷歌浏览器关联-LFQ（自行开发升级新版谷歌内核158.0.7）

插件交付：包含 ChromeEF-LFQ.dll 和 CEF-Chrome.zip，首次运行自解压无感与原官方CEF插件效果一致

## 参数说明

- **默认标题**：`'新版谷歌浏览器-' + '-' + DateTimeToStr(DateTime) + '-' + '%pagetitle%'`
- **URL**：`'http://erp.szghzb.com:88/eos/kuanshi.html?' + 'PageNumber=1&UserId=' + UserId + '&UserToken=' + UserToken`
- **打开目标页**：三项可选（EOS浏览器、操作系统浏览器、内嵌谷歌浏览器（新版158.0.7））
- **窗口打开位置**：主界面标签页 / 独立弹出窗口，两项可选
- **显示地址栏**：是否显示网址地址栏，输入网址后回车可打开地址页面
- **允许打开新窗口**：默认不允许，设置为允许会允许 target="_blank"、window.open 弹窗行为

![关联函数编辑界面](微信图片_20261222171252_310.jpg)
