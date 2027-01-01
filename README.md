# 天使☆騒々 RE-BOOT! · 小米手环移植版（新版）

> 📦 [hezdaaa 的 gal 移植合集](https://github.com/hezdaaa/hezdaaa-gal-ports) · [下载 Releases](https://github.com/hezdaaa/hezdaaa-gal-ports/releases) · [通用移植指南](https://github.com/hezdaaa/hezdaaa-gal-ports/blob/main/移植指南.md)
>
> 当前分支为 **新版 `new`**；旧版源码与转换工具在 [`main`](https://github.com/hezdaaa/tsxxreboot-miband/tree/main) 分支。

将柚子社《**天使☆騒々 RE-BOOT!**》移植到 **小米手环**（快应用，336×480 竖屏）的非官方粉丝项目。

## 📊 数据（新版）

| 项目 | 值 |
|---|---|
| 剧本 | 62,683 页 / 126 个分块 |
| 路线 | 6 位女主 + 各自后日谈；含 2 个 BAD END |
| 播放器 | 重制版：分块按需加载、存读档、流程图、CG/立绘鉴赏、快进快退 |
| 包体 | release 约 24.9 MB（重建后会因数据瘦身变小） |

## ✨ 功能

- 完整剧本 + 选项分支 + 条件路由
- 立绘身体/表情实时拼装；每个 pose 导出全部 dress
- CG 差分 alpha_composite、SD 小人、透明叠层
- 流程图（lct）、后日谈、CG 鉴赏、立绘鉴赏
- 已读标记、多槽位存档、自动播放、快进/快退
- 页面切换遮罩、30/60 帧设置

## 📁 结构

```
.
├── src/                 # 快应用源码
│   ├── app.ux
│   ├── manifest.json
│   ├── common/          # 剧本分块、char_data、图片资源、nav 等
│   └── pages/           # index / detail / settings / cgs / cgview / lhview / lct / afterstory / about / more
├── package.json
└── .gitignore
```

`sign/`（签名证书）、`build/`、`dist/`、`node_modules/` 不入库。

## 🔨 构建

```bash
npm install
npx aiot build      # 调试包
npx aiot release    # 发布包
```

需要 Node.js 18+ 与 `aiot-toolkit`；签名证书放到 `sign/`。

## 📥 下载

安装包统一发布在合集的 [Releases](https://github.com/hezdaaa/hezdaaa-gal-ports/releases)。

## ⚠️ 免责声明

个人学习/技术研究用途的非官方移植，与原作公司/发行方无关。游戏素材版权归原权利人所有；仓库内图片为手环分辨率/压缩后的测试资源，禁止商业用途、公开传播与再分发获利。请确保已合法购买正版原作。侵权请联系 **hezdaaa@gmail.com** / **307045479@qq.com**，作者会第一时间处理。

## 📄 许可

- **代码**（工具脚本、管线、快应用源码）采用 [MIT License](./LICENSE)。
- **游戏素材**（剧本、立绘、CG、背景、音乐等）版权归制作公司/发行方，不在 MIT 许可范围内，仅作个人学习/测试用途，禁止商用与再分发获利。
