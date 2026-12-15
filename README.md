# 公路狂飙（可安装版）

文件说明：
- index.html：游戏本体
- manifest.webmanifest：应用信息（名称、图标、全屏显示）
- sw.js：离线缓存，装好后断网也能玩
- icon-*.png、apple-touch-icon.png：桌面图标

## 放到 GitHub Pages（免费）
1. 登录 GitHub，新建一个公开仓库（名字随意，例如 racer）。
2. 进入仓库，点 Add file → Upload files，把本文件夹里的所有文件拖进去
   （index.html 必须在仓库最外层），点 Commit changes。
3. 进入 Settings → Pages，Source 选 Deploy from a branch，
   分支选 main，目录选 / (root)，点 Save。
4. 等一两分钟，页面顶部会出现网址，形如 https://你的用户名.github.io/racer/
5. 用手机打开这个网址，再添加到桌面：
   - iPhone：Safari 点分享按钮 → 添加到主屏幕
   - 安卓：Chrome 点右上角 ⋮ → 安装应用 / 添加到主屏幕

## 以后更新游戏
改完 index.html 重新上传后，把 sw.js 第一行的 racer-v1 改成 racer-v2（版本号加一），
手机上的旧缓存才会被替换。

## 提示
- 必须用 https 网址打开，离线缓存才会生效（github.io 默认就是 https）。
- 最高分保存在手机浏览器本地，换设备或清除网站数据后会清零。
 
