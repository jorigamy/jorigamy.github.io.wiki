## Configuration

To configure jekyll open the [`_config.yml`](https://github.com/jorigamy/jorigamy.github.io/blob/master/_config.yml) file and then read the comment added into


## Posting

To learn how to use jekyll please [read this post](https://jekyllrb.com/docs/posts/) that explane how to create a new post and how to set your own variables.

Jorigamy basic layout:

```
---
layout: post-half # the type of layout
title:  "2011 Welcome to Jekyll!" # Title, post/page
tagline: "Hello world from a new Jekyll blog"
date:   2011-11-08 22:43:35 +0100
categories: jekyll update
tags: [ jekyll, update ]
keywords: # header keywods
canonical:
img: 1.jpg # load image from /assets/images
image: assets/images/1.jpg # load image from /
floating: shard-1-5x-3.png # the floating image on the top from /assets/images
css: # load custom css from folder /assets/css/
js: # load custom css from folder /assets/js/
btn-link: https://github.com/jorigamy/jorigamy.github.io
custom-head: <meta name="theme-color" content="#0067F4" /> <!-- Load custom html code on the head of the site -->
---
```

You do not have to load all the fields in the layout, the fields that you leave empty will not be loaded by the template.

[![Previsious](https://img.shields.io/badge/Previsious-%3C%20Page-brightgreen.svg?style=flat-square)](https://github.com/jorigamy/jorigamy.github.io/wiki/2---Installation)
[![Next](https://img.shields.io/badge/Next-Page%20%3E-brightgreen.svg?style=flat-square)](https://github.com/jorigamy/jorigamy.github.io/wiki/4---Index-layout)
