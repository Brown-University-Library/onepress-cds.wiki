_Our notes on how we did things in 2017._

# Dev process
The github repo (of which this wiki is a part) is for the theme we are using called onepress-cds. It is a child of the [onepress theme](https://wordpress.org/themes/onepress/). The theme only covers appearance and function; the content is found on the hosted Wordpress.

# Workflow
Changes are tested on local instances, which are then pushed to the github repo, which is intermittently pulled down onto WorfDev.

# Issues list
We have been maintaining our to-do list as an issues list belonging to this repo.

# Catlist-based listings
Many (all?) of the dynamic listings in the site use the catlist shortcode. These lists can look quite different, and the formatting of these listings is set in a variety of places -- including in [the catlist shortcode](https://wordpress.org/plugins/list-category-posts/), the theme CSS, and (in extreme cases) in [custom catlist templates](https://github.com/picandocodigo/List-Category-Posts/wiki/Template-System).

## Front-page featured projects
The front page has a listing of featured projects -- this is achieved through a custom template defined at [/wp-content/themes/onepress-cds/list-category-posts/project-list-front-page.php](https://github.com/Brown-University-Library/onepress-cds/blob/master/list-category-posts/project-list-front-page.php) and in the CSS at [/wp-content/themes/onepress-cds/style.css](https://github.com/Brown-University-Library/onepress-cds/blob/master/style.css). The three featured projects are pulled randomly from the list of all projects using a catlist option. We investigated whether it’s possible to have those three random projects then alpha-sorted, but it’s [not a supported feature](https://github.com/picandocodigo/List-Category-Posts/issues/242) at the moment. 

## Expertise pages' featured projects listing

Use the following shortcode: `[catlist name=CATEGORY_NAME orderby=name order=asc numberposts=-1]`. If we wanted to add thumbnails to the lists, we could add in the following `thumbnail=yes force_thumbnail=yes thumbnail_size=medium` to the short code.

## Projects page

The *Featured projects* and *Mellon Projects* sections are maintained manually (i.e. through editing the HTML). The *Other projects* and *Special Collections Projects* listings are generated automatically but pulling from categories.

*Other projects* pulls from the category *Web site location &rarr; Projects page - other projects* (which is category #256)

*Special Collections Projects* pulls from the category *Project &rarr; Digital Library Collection* (which is category #2)

## People page

### Alumni list
The People-page alumni list is powered by catlist. Each person is created as a post and given the category alumni. Catlist then pulls the whole thing using `[catlist name=alumni orderby=name order=asc numberposts=-1]`. In order to have it respect sorting by last name, the permalink for each post has to be changed. For example, the post Paul Canton needs to have its permalink be `~/canton-paul`. 

### Current staff and student list
At the moment, the current staff and students on the site are made as pages rather than posts. They are arranged on the page with the Shortcodes Ultimate plugin. After launch, it would probably be ideal to convert current staff and students into posts and use catlist. The advantage of this is converting people to alumni would be relatively easy, as we would just turn the category from “people” to “alumni.” If we were using catlist, we would want to make the person’s photo to be the featured photo on the post. We would certainly have to restyle the catlist output to have it look like it currently does with Shortcodes Ultimate.

## Project pages _not_ hosted on Wordpress

Some projects link straight to a resource e.g. Andrew's DMP projects, the Mellon projects. However, `catlist` pulls from posts -- so you need to create a post as a placeholder, then put a *redirect* on that post to the eventual target page.

Here's how to do that: create an empty post with a title and assign one or more categories (so it will show up on the `catlist` listing). At the bottom, use the *Page Links To* section to point to the external URL.

Now, the entry appears in the `catlist` listing and links directly to an external URL.

# Calendar

There are a number of calendars used in the site - typically for workshop listings. They can be found on the front page as well as all the expertise pages and people pages.

These are inserted using a shortcode `[cds_cal]`, which is defined in [functions.php](/Brown-University-Library/onepress-cds/blob/master/functions.php) -- look for the function `get_cds_calendar()`

The shortcode has a couple of options:
- `scope` can be `next_7_days` or `this_year` -- e.g. `[cds_cal scope="this_year"]`
- `category` as defined in LiveWhale calendar -- e.g. `[cds_cal category="Workshop"]`

It uses the LiveWhale calendar API - which is [explored here](https://livewhale.desk.com/customer/portal/topics/626062-livewhale-api/articles?b_id=4245) It pulls from the calendar [all items tagged with #CDS](https://brownlibrary.lwcal.com/live/rss/events/tag/CDS/)

Note that currently there is a hard-coded heading for the front page that is only displayed when there are events to show. This is a kludge (nothing like that should be hard-coded in PHP) -- the heading text should really be passed as an argument of the shortcode from the WP code itself.

(This shortcode was developed by PR)

# Plugins used
- [List Category Posts](https://github.com/picandocodigo/List-Category-Posts) (AKA catlist)
- [Shortcodes Ultimate](https://gndev.info/shortcodes-ultimate/)
- [Page Links To](http://txfx.net/wordpress-plugins/page-links-to/)
- [Disable Comments](https://wordpress.org/plugins/disable-comments/)