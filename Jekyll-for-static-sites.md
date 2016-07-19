## Overview

Customers are asking to create corporate web sites, blogs and any other types of static sites. By static sites, I mean sites where the content does not comes from data created by the users but just be content editors that create content manually like this article in shefing-kb wiki.

Moreover, we have an opportunity that requires from us to create on the fly a static site for a user that will start using our CMS tool. Then we're dealing with a static site that is created dynamically. It's still a static site in the sense that the content stay static.

## Most common way to create static sites today

Today most of static sites that must be edited by people not familiar with HTML/CSS will be likely using [Wordpress](http://wordpress.org), or [Drupal](https://www.drupal.org/). Other popular CMS (Content Management System) such as Juimla, and many others (see http://cms-software-review.toptenreviews.com/). 

The drawbacks of these systems is that because they are full scale (PHP for the most) applications running on top of a database (mySQL most often) so they are slower, they are more complex to maintain and enhance and they are more expensive to run within the cloud. 

## About Jekyll 

*[Jekyll] (https://jekyllrb.com/) is a kind of compiler, that translates simple text written in [markdown](https://en.wikipedia.org/wiki/Markdown) or other simplified markup languages and will compile it to html/css. So you can enable users to edit or create content easily. For design intensive pages (home pages), we can even have straight html.
*Jekyll makes use of [YAML](http://yaml.org) in what they call [front matter](https://jekyllrb.com/docs/frontmatter/), that is basically a YAML headers that when present is interpreted by Jekyll

    ---
    layout: post
    title: Blogging Like a Hacker
    ---

will mean that the variable 'layout' is assigned the value 'post'.

*Jekyll has also some type of templates that enable writers to have some level of dynamic capacities, that is purely client side: 
  `{{ site.time | date_to_string }}` 

## Jekyll resources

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
Nice client side editing, see [Visual Editor documentation] (https://docs.cloudcannon.com/editing/visual-editor/).

### Testing domains

See [Documentation page] (https://docs.cloudcannon.com/domains/testing-domains/)

### Agency driven features
It allows to have all sites served from 
<client>.shefing.com, so all clients feel that they are in shefing hosting

And many other features: 404 pages, contact forms, 

## Other hosting solutions

* AWS S3 hosting, see [From Wordpress to Jekyll: My new blog setup](https://www.nczonline.net/blog/2015/08/wordpress-jekyll-my-new-blog-setup/)