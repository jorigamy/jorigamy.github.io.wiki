## Configuration

To configure jekyll open the [`_config.yml`](https://github.com/jorigamy/jorigamy.github.io/blob/master/_config.yml) file and then read the comment added into


## Posting

To learn how to use jekyll please (read this post)[https://jekyllrb.com/docs/posts/] that explane how to create a new post and how to set your own variables.

Jorigamy basic layout:

```
---
layout: index # the type of layout
group: "navigation" # if the page/post will be display in the top menu
title: Home # Title, post/page
tagline: The awesome description
css: # load custom css from folder /assets/css/
js: # load custom css from folder /assets/js/
keywords: # header keywods
canonical:
img:
image: assets/images/shard-1-5x-3.png
custom-head: <meta name="theme-color" content="#0067F4" /> <!-- Load custom html code on the head of the site -->
---
```

You do not have to load all the fields in the layout, the fields that you leave empty will not be loaded by the template.

[![Previsious](https://img.shields.io/badge/Previsious-%3C%20Page-brightgreen.svg?style=flat-square)](https://github.com/jorigamy/jorigamy.github.io/wiki/Installation)
# [![Next](https://img.shields.io/badge/Next-Page%20%3E-brightgreen.svg?style=flat-square)](https://github.com/jorigamy/jorigamy.github.io/wiki/Installation)