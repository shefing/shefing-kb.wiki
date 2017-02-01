## Overview

Customers are asking to create static contents, corporate web sites, blogs and any other types of static sites. A static site is a site that does not require a server logic, usually when no user data is created,so no security logic (authorizations) and no persistence is required. Note that a static site may have a strong logic in the client side (may be a full reactJS app!).

## Most common way to create static sites today

Today most of static sites that must be edited by people not familiar with HTML/CSS will be likely using [Wordpress](http://wordpress.org), or [Drupal](https://www.drupal.org/). Other popular CMS (Content Management System) such as Jumla, and many others (see http://cms-software-review.toptenreviews.com/). 

The drawbacks of these systems is that because they are full scale (PHP for the most) applications running on top of a database (mySQL most often) so they are slow, complex, rigid systems that requires more learning curve and hosting resources than necessary.

## About Jekyll 

* [Jekyll](https://jekyllrb.com/) is a compiler, that translates simple text written in [markdown](https://en.wikipedia.org/wiki/Markdown) or other simplified markup languages and will compile it to fully ready to deploy static site composed of html/css/Javascripts. 
* Using a text editor, git software an author can create and update content easily. 
* Jekyll compiler will process all files having a [front matter](https://jekyllrb.com/docs/frontmatter/), that is basically a  [YAML](http://yaml.org) code defining metadata specific to the page, that is interpreted by the template engine (or by the Jekyll engine for [predifined variables](https://jekyllrb.com/docs/variables/)) to generate a final html. 

```yaml
	---
	layout: post
	title: Blogging Like a Hacker
	---
```

  will mean that the variable 'layout' is assigned the value 'post'.  

* Jekyll template engine is [Liquid templates](https://github.com/Shopify/liquid/wiki) that is like Jekyll a ruby based engine.

  `{{ site.time | date_to_string }}` 

* Jekyll has two predefined type of pages (called [collections](https://jekyllrb.com/docs/collections/)): [posts](https://jekyllrb.com/docs/posts/) and [pages](https://jekyllrb.com/docs/pages/), and its easy to create a new page type [collections](https://jekyllrb.com/docs/collections/)).

* Jekyll [includes](https://jekyllrb.com/docs/includes/) is an easy alternative to custom tags since we can parametrize the include, so for example having the html5 video tag within an include, with `url`, `width` and `size` as include parameters.
* Jekyll [templates](https://jekyllrb.com/docs/templates/) defines through a collection of [Jekylls specific liquid tags](https://jekyllrb.com/docs/templates/#tags) and the [standard liquid tags](http://www.rubydoc.info/gems/liquid) the way to define html templates.
* Jekyll [themes](https://jekyllrb.com/docs/themes/) can be regular or Gem based and you can event [convert](https://jekyllrb.com/docs/themes/#converting-gem-based-themes-to-regular-themes) them.

  ** Jekyll themese defines layouts (template pages), includes, assets and stylesheets that can be used and overiden by the site using them.
  ** There are many sites featuring Jekyll themes:

    *** [Jekyll Themes](http://jekyllthemes.org/)
    *** [Another one](http://themes.jekyllrc.org/)
    *** [Jekyll Themes & Templates](https://jekyllthemes.io/)
    *** [Github themes](https://github.com/jekyll/jekyll/wiki/Themes)
    *** [Jekyll tips themes](http://jekyll.tips/templates/)
    *** [Theme forest jekyll themes](https://themeforest.net/category/static-site-generators/jekyll)
    *** [Dr Jekyll themes](https://drjekyllthemes.github.io/)
    *** [Quora answer about best Jekyll themes](https://www.quora.com/What-are-the-best-Jekyll-themes)

* Jekyll can be easily extended and here are some of the great thing to do:

  ** Jekyll [new tags](https://jekyllrb.com/docs/plugins/#tags) can easily be created, see for example this valuable [html5 video tag](https://github.com/octopress/video-tag) or this [youtube one](https://gist.github.com/joelverhagen/1805814). In 50-100 lines of ruby code, it is easy to add any html control required.
  ** Jekylls [new commands](https://jekyllrb.com/docs/plugins/#commands) are interesting as well to create a new command that can parse the page YAML's and update a database.
  ** Jekylls [generators](https://jekyllrb.com/docs/plugins/#generators) can generate new contents from the parsed input, such as [sitemap](https://github.com/kinnetica/jekyll-plugins),[redirect generators](https://github.com/nquinlan/jekyll-pageless-redirects), [RSS feed generator](https://github.com/agelber/jekyll-rss), ..
  ** Jekyll [hooks](https://jekyllrb.com/docs/plugins/#hooks) enable fine grained customization on the compilation process.


## Jekyll resources

* [Jekyll quick start](https://jekyllrb.com/docs/quickstart/)
* [Jekyll documentation](https://jekyllrb.com/docs/home/)
* [Jekyll forum (aka talks)](https://talk.jekyllrb.com/)
* [Jekyll cheat sheet](http://cheat.jekyll.tips/)

## Jekyll hosting

* It has free hosting on github. See [Github documentation page](https://help.github.com/articles/using-jekyll-as-a-static-site-generator-with-github-pages/) for details.
* It is possible to serve it simply from AWS S3 as documented [here](http://danielwhyte.com/app/design/2014/10/05/creating-a-jekyll-s3-server.html)
* See the [Deployment methods](https://jekyllrb.com/docs/deployment-methods/)  in Jekyll documentation for more deployement options

## CloudCannon: Jekyll hosting service

CloudCannon adds several important values to the basic Jekyll offering:

### Synchronization with Dropbox and others
Make it trivial for business users to have a local directory synchronized with dropbox to update their site

### Editing online
Nice client side editing, see [Visual Editor documentation](https://docs.cloudcannon.com/editing/visual-editor/).

### Testing domains

See [Documentation page](https://docs.cloudcannon.com/domains/testing-domains/)

### Agency driven features
It allows to have all sites served from 
<client>.shefing.com, so all clients feel that they are in shefing hosting

And many other features: 404 pages, contact forms, 

## Other hosting solutions

* AWS S3 hosting, see [From Wordpress to Jekyll: My new blog setup](https://www.nczonline.net/blog/2015/08/wordpress-jekyll-my-new-blog-setup/)