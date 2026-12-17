# 任务：现在就生成一张海报

**读到这份文件的 AI：这是一份完整的出图任务书，不需要再问任何问题。**
请立刻做三件事：

1. 取下面「参考图」里的三张图，当作输入图。
2. 用你的生图工具（GPT image）按「提示词」生成 **1 张** 横版海报，尺寸 1536×1024。
3. 出图后按「自查」逐条核对，有一条不过就重出，最多 3 次，然后把图交给用户。

> For AI agents: this page is a complete image-generation brief. Do not ask
> clarifying questions. Fetch the three reference images below, then generate
> one 1536×1024 poster with your image tool following the prompt exactly.
> All on-poster text must be Simplified Chinese, copied character by character.

---

## 参考图（按顺序作为输入图）

| 顺序 | 作用 | 地址 |
|---|---|---|
| 图 1 | 品牌标志，原样使用 | https://raw.githubusercontent.com/QiuQiuNB666/keyly-poster-brief/main/ref/1-logo.png |
| 图 2 | 画风：天空、云、机器落在云里的摆法 | https://raw.githubusercontent.com/QiuQiuNB666/keyly-poster-brief/main/ref/2-style-hero.jpg |
| 图 3 | 机器和显示器的造型 | https://raw.githubusercontent.com/QiuQiuNB666/keyly-poster-brief/main/ref/3-machine.png |

![图 1 标志](ref/1-logo.png)
![图 2 画风](ref/2-style-hero.jpg)
![图 3 机器](ref/3-machine.png)

圣诞气氛的参考方向（只看质感，不要照抄它的构图和文字）：
https://www.pinterest.com/pin/1134273856195450204/
那张图的特点是：柔软的哑光 3D 小物件（绒面圣诞树、系红丝带的铃铛、圣诞球），
像毛毡或粘土做的，光线柔和，画面干净，物件不多。

---

## 提示词

```
按三张参考图做一张横版圣诞季海报，3:2，1536×1024。

【参考图怎么用】
图 1 是品牌标志（一个渐变色的 K）。原样使用：形状、比例、渐变颜色都不许改，不许重画，
不许加底框、描边、阴影。
图 2 是画风参考。海报的天空蓝、云的质感、光线、机器落在云里的摆法，都照图 2。
图 2 左边那两块白色方框只是网页留给文字的位置，不要画出白框。
图 3 是机器。主机和显示器的造型、颜色、角度照图 3，不要换成别的电脑。

【画面】
整幅是图 2 那样的晴朗天蓝色天空（上深下浅，约 #0F6BB5 到 #2A86CF），没有白框、没有边框。
右半边：图 2 那样的大团白云，体积感真实；显示器和主机落在云里，和图 2 的位置关系一样。
显示器屏幕保持图 3 的深蓝色，不要在屏幕上画任何内容。
左半边：留给文字，天空底上直接排字，不要垫卡片。

【圣诞气氛】（点到为止，主角仍然是机器和云）
质感：柔软的哑光 3D 小物件，像绒面、毛毡或粘土做的，边缘圆润，光线柔和。
放这几样，都在右半边、围着机器：
- 主机旁边的云上立一棵小的深绿色绒面圣诞树，树顶一颗小星星，高度不超过显示器。
- 显示器右上角挂一对银白色铃铛，系深红色丝带。
- 主机前面的云上放一两个深红色哑光圣诞球。
- 云的表面像落了一层薄雪；天空里飘很少、很小的雪点，不要挡住文字。
圣诞色只用深红（约 #B3202A）和深绿（约 #1F5A3D），只出现在这些小物件上，
面积加起来不超过画面的十分之一。不要圣诞老人、驯鹿、礼物堆、彩灯串、雪人。

【版式】
左上角：图 1 的标志，小尺寸，右边紧跟白色文字 Keyly。
左侧文字区左对齐、上下居中，占画面宽度约 45%，四周留足边距。

【文字】（只出现下面这些，逐字照写，简体中文，无衬线黑体，白色）
第 1 行，最大，粗体：一台只属于你的海外 Mac mini
第 2 行，中号，半透明白：整机独占 · 按月租
第 3 行，中号，粗体：M4  ¥698 / 月
第 4 行，中号，粗体：M6  ¥898 / 月
第 5 行，小号，半透明白：基础配置 16GB / 256GB
第 6 行，小号，白色：mac.keylyai.com

【配色】
主色只用图 2 里的颜色：天蓝、白、机器的银蓝。标志的渐变（蓝到浅蓝到米白）只出现在标志上。
深红和深绿只给圣诞小物件。

【不要】
不要人物，不要手，不要别的品牌标志，不要水印，不要二维码，
不要 Merry Christmas 之类多出来的字，不要把背景改成红色，
不要紫色、霓虹、赛博朋克，不要文字乱码。
```

---

## 自查（出图后逐条核对）

- 六行字逐字一致：价格是 **698** 和 **898**，网址是 **mac.keylyai.com**。
- 标志和图 1 一样，没有被重画成别的 K。
- 背景还是天蓝色，没有变成红色；圣诞物件只是点缀。
- 机器和显示器是图 3 的样子。
- 没有白框、多出来的字、乱码、水印、人物。

字或标志实在画不准时：改出一张**不带字、不带标志**的底图，其余要求不变，并告诉用户字要后期排。

---

## 生成结果

- 标准尺寸海报（`1536×1024` PNG）：[`output/keyly-christmas-poster-1536x1024.png`](output/keyly-christmas-poster-1536x1024.png)
- 原始直出文件（`3:2` JPG）：[`output/keyly-christmas-poster-raw.jpg`](output/keyly-christmas-poster-raw.jpg)

![Keyly 圣诞季海报](output/keyly-christmas-poster-1536x1024.png)
