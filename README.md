# TEKİR · Digital Magazine

[Visit the website](https://www.xn--kentktphanecilik-nzbb.digital/) · [Issue 1](https://www.xn--kentktphanecilik-nzbb.digital/dergi.html) · [Issue 2](https://www.xn--kentktphanecilik-nzbb.digital/dergi2.html)

I built this website for the Library Club at Istanbul Kent University. Readers can browse the magazine archive, open an issue in the browser or download the PDF.

![TEKİR homepage with the issue archive and club introduction](docs/tekir.jpg)

## Inside the reader

The [JavaScript reader](assets/js/viewer.js) uses PDF.js to render pages. Readers can jump directly to a numbered page, zoom in on the text and switch to full screen.

| File | Purpose |
| --- | --- |
| [index.html](index.html) | Magazine homepage and issue archive |
| [dergi.html](dergi.html) and [dergi2.html](dergi2.html) | Reading pages for the first two issues |
| [kulup.html](kulup.html) and [hakkinda.html](hakkinda.html) | Club and publication information |

## Local preview

From the repository root, run `python -m http.server 8000 --bind 127.0.0.1` and open [localhost:8000](http://localhost:8000/). Serving the files over HTTP lets the reader load its PDF and worker files.

## Türkçe

TEKİR, İstanbul Kent Üniversitesi Kütüphanecilik Kulübü için geliştirdiğim dijital dergi sitesidir. Okurlar arşivden bir sayı seçebilir, sayfa numarasıyla dergide gezinebilir ve PDF dosyasını indirebilir.
