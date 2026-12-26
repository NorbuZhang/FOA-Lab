# FOA Lab

[Open FOA Lab](https://algorithmsarefun.haohu999999.chatgpt.site/?lang=en#home) · [中文课程地图](https://algorithmsarefun.haohu999999.chatgpt.site/?lang=zh#home) · [Download ZIP](https://github.com/NorbuZhang/FOA-Lab/raw/refs/heads/main/FOA-Lab.zip)

I built FOA Lab while revising for COMP10002 Foundations of Algorithms at the University of Melbourne in Semester 2, 2026. You can step through 17 algorithms and explore 23 related concepts in English or Chinese.

我在复习墨大 COMP10002 时做了这个网站。你可以改输入、逐步播放动画，对照右侧高亮的 C 代码，看每一步读了什么、改了什么。

## Try it

- [KMP](https://algorithmsarefun.haohu999999.chatgpt.site/?lang=en#kmp) · Build the failure table or skip straight to the search. 逐步构建 F 表，观察失配后能保留哪些字符。
- [Heapsort](https://algorithmsarefun.haohu999999.chatgpt.site/?lang=en#heap) · Follow each swap in the tree and the array. 对照堆和数组，查看一次交换如何改变两个视图。
- [Structures](https://algorithmsarefun.haohu999999.chatgpt.site/?lang=en#learn/structs) · Compare `a.score`, `p->score` and `(*p).score`. 跟着指针找到结构体成员的内存地址。

## Run locally · 本地运行

Download [FOA-Lab.zip](https://github.com/NorbuZhang/FOA-Lab/raw/refs/heads/main/FOA-Lab.zip), extract it and open `index.html` in your browser. The archive includes all the HTML, CSS, JavaScript, images, C files and study guides. 解压后直接打开 `index.html` 即可使用。也可以在项目根目录运行以下命令。

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://127.0.0.1:8000/). The site uses plain HTML, CSS and JavaScript.

## Study materials · 复习资料

- [Algorithm guide](https://algorithmsarefun.haohu999999.chatgpt.site/Algorithm-Guide.md) · [算法总览](https://algorithmsarefun.haohu999999.chatgpt.site/%E7%AE%97%E6%B3%95%E6%80%BB%E8%A7%88.md)
- [Concept notes](https://algorithmsarefun.haohu999999.chatgpt.site/Review-Notes-en.md) · [知识点整理](https://algorithmsarefun.haohu999999.chatgpt.site/Review-Notes-zh.md)
- [C reference bundle · C 参考代码下载](https://algorithmsarefun.haohu999999.chatgpt.site/C-reference.zip)

This is a student revision project by [NorbuZhang](https://github.com/NorbuZhang). Individual topics cite the lecture slides and, where applicable, Alistair Moffat’s textbook. Professor Moffat’s portrait is used with his permission for this site.
