# FOA Lab

**English** · [简体中文](README.zh-CN.md)

[Open FOA Lab](https://algorithmsarefun.haohu999999.chatgpt.site/?lang=en#home) · [Download the offline ZIP](https://github.com/NorbuZhang/FOA-Lab/raw/refs/heads/main/FOA-Lab.zip)

I built FOA Lab while revising for COMP10002 Foundations of Algorithms at the University of Melbourne in Semester 2, 2026. It covers 17 algorithms and 23 related concepts in English and Chinese. Change an input, step through the animation and follow the highlighted C code to see what each operation reads or changes.

## Try it

- [Knuth–Morris–Pratt](https://algorithmsarefun.haohu999999.chatgpt.site/?lang=en#kmp) — Build the failure table, then see which characters you can reuse after a mismatch.
- [Heapsort](https://algorithmsarefun.haohu999999.chatgpt.site/?lang=en#heap) — Follow each swap in the tree and the array at the same time.
- [Structures](https://algorithmsarefun.haohu999999.chatgpt.site/?lang=en#learn/structs) — Trace how `a.score`, `p->score` and `(*p).score` reach the same memory location when `p` points to `a`.

## Run locally

Extract `FOA-Lab.zip` and open `FOA-Lab/index.html` in your browser. The archive includes the complete site source, images, C examples and study guides.

To use a local server, run the following command from the folder containing `index.html` and open [localhost:8000](http://127.0.0.1:8000/).

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## Study materials

[Algorithm guide](https://algorithmsarefun.haohu999999.chatgpt.site/Algorithm-Guide.md) · [Concept notes](https://algorithmsarefun.haohu999999.chatgpt.site/Review-Notes-en.md) · [C examples](https://algorithmsarefun.haohu999999.chatgpt.site/C-reference.zip)

FOA Lab is a student project by [NorbuZhang](https://github.com/NorbuZhang). Each topic cites its lecture sources and, where applicable, Alistair Moffat’s textbook. Professor Moffat’s portrait is used with his permission for this site.
