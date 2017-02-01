## Overview

Customers are asking to create static contents, corporate web sites, blogs and any other types of static sites. A static site is a site that does not require a server logic, usually when no user data is created,so no security logic (authorizations) and no persistence is required. Note that a static site may have a strong logic in the client side (may be a full reactJS app!).

## Most common way to create static sites today

Today most of static sites that must be edited by people not familiar with HTML/CSS will be likely using [Wordpress](http://wordpress.org), or [Drupal](https://www.drupal.org/). Other popular CMS (Content Management System) such as Jumla, and many others (see http://cms-software-review.toptenreviews.com/). 

The drawbacks of these systems is that because they are full scale (PHP for the most) applications running on top of a database (mySQL most often) so they are slow, complex, rigid systems that requires more learning curve and hosting resources than necessary.

## About Jekyll 

*[Jekyll](https://jekyllrb.com/) is a compiler, that translates simple text written in [markdown](https://en.wikipedia.org/wiki/Markdown) or other simplified markup languages and will compile it to fully ready to deploy static site composed of html/css/Javascripts. 
* Using a text editor, git software an author can create and update content easily. 
*Jekyll makes use of [YAML](http://yaml.org) in what they call [front matter](https://jekyllrb.com/docs/frontmatter/), that is basically a YAML headers that when present is interpreted by Jekyll

    ---
    layout: post
    title: Blogging Like a Hacker
    ---

will mean that the variable 'layout' is assigned the value 'post'.

*Jekyll is using a template engine [Liquid templates](https://github.com/Shopify/liquid/wiki) that enable to create templates with dynamic capacities, that will be used either at compile time:

  `{{ site.time | date_to_string }}` 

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