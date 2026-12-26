# FOA Lab

[English](README.md) · **简体中文**

[打开中文版](https://algorithmsarefun.haohu999999.chatgpt.site/?lang=zh#home) · [下载离线版](https://github.com/NorbuZhang/FOA-Lab/raw/refs/heads/main/FOA-Lab.zip)

我在复习墨尔本大学 2026 年第二学期的 COMP10002《算法基础》时做了 FOA Lab。网站收录了 17 个算法和 23 个相关知识点，支持中英文切换。你可以修改输入，逐步播放动画，对照高亮的 C 代码，看看每一步读取了什么、修改了什么。

## 试试这三个演示

- [KMP 字符串匹配](https://algorithmsarefun.haohu999999.chatgpt.site/?lang=zh#kmp) — 先构建失配表 F，再看匹配失败时，哪些字符可以保留，下一次从哪里开始比较。
- [堆排序](https://algorithmsarefun.haohu999999.chatgpt.site/?lang=zh#heap) — 对照树和数组，观察交换两个节点时，数组中的哪两个位置跟着变化。
- [结构体](https://algorithmsarefun.haohu999999.chatgpt.site/?lang=zh#learn/structs) — 当 `p` 指向 `a` 时，跟着箭头看 `a.score`、`p->score` 和 `(*p).score` 如何访问同一块内存。

## 本地运行

解压 `FOA-Lab.zip`，用浏览器打开 `FOA-Lab/index.html` 即可。压缩包里包含完整的网页源码、图片、C 语言示例和复习资料。

如果想用本地服务器预览，在 `index.html` 所在的文件夹中运行以下命令，然后打开 [localhost:8000](http://127.0.0.1:8000/)。

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## 复习资料

[算法总览](https://algorithmsarefun.haohu999999.chatgpt.site/%E7%AE%97%E6%B3%95%E6%80%BB%E8%A7%88.md) · [知识点整理](https://algorithmsarefun.haohu999999.chatgpt.site/Review-Notes-zh.md) · [C 语言参考代码](https://algorithmsarefun.haohu999999.chatgpt.site/C-reference.zip)

FOA Lab 是 [NorbuZhang](https://github.com/NorbuZhang) 制作的个人复习项目。各主题标注了对应的课程讲义，涉及 Alistair Moffat 教材的内容也标注了书中出处。网站使用的 Moffat 教授照片已获得本人许可。
