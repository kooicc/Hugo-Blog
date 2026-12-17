Hi 💌	

这是我的博客，基于 [Hugo+PaperMod](https://github.com/adityatelange/hugo-PaperMod) & [Cloudflare Pages](https://pages.cloudflare.com/)	

[Cloudflare | 随时随地连⁠接、保⁠护、构建](https://www.cloudflare.com/zh-cn/)<a href="https://pages.cloudflare.com/"><img src="https://deploy.workers.cloudflare.com/button" alt="Deploy to Cloudflare" style="display: inline; height: 30px; vertical-align: middle;"></a>

<img src="https://iqiyi.com/favicon.ico" style="width:21px;height:21px;display:inline-block;vertical-align:middle;position:relative;top:-2px;margin-right:4px;"> ：自然纪录片、社会历史

<div style="display: flex; gap: 15px; flex-wrap: wrap;">
  <div style="text-align: center;">
    {{< figure src="/images/about/Blue-Planet-II.webp" alt="蓝色星球" width="200" caption="[《蓝色星球》](https://movie.douban.com/subject/1325007/)" >}}
  </div>
  <div style="text-align: center;">
    {{< figure src="/images/about/Planet-Earth-II.webp" alt="地球脉动" width="191" caption="[《地球脉动》](https://movie.douban.com/subject/26979545/)" >}}
  </div>
  <div style="text-align: center;">
    {{< figure src="/images/about/zhuyuanzhang.jpg" alt="百家讲坛" width="217" caption="[《百家讲坛：明太祖朱元璋》](https://movie.douban.com/subject/27202894/)" >}}
  </div>
</div>
<img src="https://y.qq.com/favicon.ico" style="width:21px;height:21px;display:inline-block;vertical-align:middle;position:relative;top:-2px;margin-right:4px;"> ：李宗盛、孙燕姿、邓紫棋、霉霉Taylor Swift;

<img src="https://lol.qq.com/favicon.ico" style="width:21px;height:21px;display:inline-block;vertical-align:middle;position:relative;top:-2px;margin-right:4px;">：NAS网络存储、业余无线电、LOL海克斯大乱斗;

<img src="https://ssl.gstatic.com/ui/v1/icons/mail/images/favicon_gmail_2026_v2.ico
" style="width:20px;height:20px;display:inline-block;vertical-align:middle;position:relative;top:-2px;margin-right:4px;">：<8bps@proton.me>


## 如果内容对你有所帮助，希望能得到您的赞赏☕️

<img src="/images/donations/wechat.png" width="480" alt="微信赞赏码">

<br>✅ 向对方展示我的名字--赞赏记录

<div style="display: flex; align-items: center; gap: 1rem; margin-bottom: 1rem;">
  <img src="/images/donations/Iris.jpg" width="48" height="48" style="border-radius: 50%;">
  <div>
    2026-06-08 11:16:26 收到来自 <strong>Iris</strong> ¥6.60 感谢支持！
  </div>
</div>

<div style="display: flex; align-items: center; gap: 1rem; margin-bottom: 1rem;">
  <img src="/images/donations/liangpaopao.jpg" width="48" height="48" style="border-radius: 50%;">
  <div>
    2026-06-08 11:17:13 收到来自 <strong>梁泡泡🎃</strong> ¥8.80 感谢支持！
  </div>
</div>


## Cloudflare Pages 部署建议

- Framework preset：Hugo
- Build command：`hugo --gc --minify`
- Build output directory：`public`
- 建议在 Cloudflare Pages 环境变量中固定 `HUGO_VERSION`，并使用 Hugo Extended 版本。
- 本仓库通过 Git submodule 引入 PaperMod；确保构建环境检出子模块（若 Pages 构建未包含子模块，请改为将主题作为普通目录纳入仓库）。

本次维护保留原有文章、图片、菜单、搜索、归档、PaperMod 主题和自定义目录布局。
