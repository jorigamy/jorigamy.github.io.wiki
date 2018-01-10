## Host on Github Pages

[Github pages](https://pages.github.com/) offer the possibility to host your project feel free to [use this guide](https://jorigamy.github.io/start.html) or if you are confident with Jekyll and Github read below ⬇️.

I usually use [organization](https://github.com/blog/674-introducing-organizations) to do that, but you can host on your repository area by rename it into `github_username.github.io` and get hosted for your user name site.

To create a new organization click on the icon with the 'more' symbol, top-right on the GitHub menu and then click on the 'New Organization' entry.

Now you need to [fork this repository](https://github.com/jorigamy/jorigamy.github.io/) and add it to your github organization, and rename it in the repository settings into `organization_name.github.io`.

After that go to the repo, open the file `_config.yml` (in the root of the project) and edit the `url:` field with your repo name and the https:// : `url: "https://organization_name.github.io"`.

In the `config.yml` file you'll find all the configuration steps to edit the info of your site, take a look into and edit what you need, leave blank what you never need.

# Host on Cloud Cannon

By [Deploy with cloudcannon](https://cloudcannon.com/), you'll be able to host your jekyll site in an amazing environment that allows you to use Jekyll in a visual way.

On first you need to [fork this repository](https://github.com/jorigamy/jorigamy.github.io/) and add it to your github organization, and rename it as you prefer.

Now go to cloud cannon log in with your github account, push create a site button, enter the name of your project and hit enter.

You will be redirected on the main page of your project, now press the Connect github repository button and search among your repositories the project on which you just made fork and press connect repo.

Now Cloud Cannon will process your repository and upload files to the cloud. After a short time the site will be available at the address indicated at the top right of the web page, while clicking on settings you can change the name of your project and assign your own custom domain to the project.

# Host on Netlify

Netlify is the easyest way to serve Jorigamy, you can click this button: 

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/jorigamy/jorigamy.github.io) 

and after the registration to netlify with your github account, the system will create a new repository in your github account where will be hosted the Jekyll site.

Next you will be asked to add your domain or change the free domain that Netlify provides.

Done.

Another deploy guide for netlify https://www.netlify.com/blog/2015/10/28/a-step-by-step-guide-jekyll-3.0-on-netlify/

# Host on Site Leaf

To set it up to works well with https://manage.siteleaf.com/ read this guide

[![Previsious](https://img.shields.io/badge/Previsious-%3C%20Page-brightgreen.svg?style=flat-square)](https://github.com/jorigamy/jorigamy.github.io/wiki/1---Get-started)
[![Next](https://img.shields.io/badge/Next-Page%20%3E-brightgreen.svg?style=flat-square)](https://github.com/jorigamy/jorigamy.github.io/wiki/3---Usage)
