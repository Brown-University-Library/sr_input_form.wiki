# Templates
## new_flow_stuff
????
- are we committed to bootstrap?
-- if so, we should upgrade to Bootstrap 5
- upgrade to FontAwesome 6, use kit?
- has CSS in `<head>`
- inline styles???
~~
## base.html
- has CSS in `<head>`
- uses absolute, not relative units
- we might want to reconsider using jQuery; Bootstrap 5 is designed to be used without jQuery
- maybe reconsider if/else flow of `{% if user_is_authenticated %} `in header -- start with assumption of anonymous user, else authenticated? might be more concise
~~
_has been completely written for the new-flow/redesign_

## browse.html
- has CSS in `<head>`
- what on _earth_ are the 25 empty `.slickgrid` declarations for?

## browse_login.html
- loads an old version of Bootstrap? 
-- nb: this is true for many other templates, Bootstrap should probably be in base.html
- has CSS in `<head>`
- has a delete block TODO in HTML
- *do we need this file if we have `login_form.html`?*

## browse_tabulator.html
- oh we're so close to using SASS partials with this page-specific CSS file link!
- okay we gotta have a master list of these libraries and what they're for
- please do not start your open-on-load modal with an h5, you're making the screenreaders cry
- do not love the hotlinked images, makes us dependent on external resources in a non-CDN way
-- should probably put the TK images in `/static/img`, possibly as SVG or sprite
- footer acknowledgements should be a template, it's been used at least twice so far
-- should acknowledgements just be in the `base.html`?

## denormalized_document.html
- I definitely need a human to explain this to me

## document_edit.html
- has CSS in `<head>`
- there are a _ton_ of js functions in here, why are they not in a specific js file in the `static` directory?

## document_index.html
- has CSS in `<head>`

## editor.html
- this is ...javascript. entirely javascript.

## entrant_edit.html
- has CSS in `<head>`
- I don't love the use of `<span>` -- they're semantically meaningless, and we want to make sure this is screenreader-friendly
- again, a lot of js in this template

## login_form.html
- has CSS in `<head>`
- I love the class name `.please_shib`

## people.html
- has CSS in `<head>`
- `<h1 id="list_heading">Comprehensive List of People</h2>`

## person_view.html
- has CSS in `<head>`

## record_edit.html
- has CSS in `<head>`
- has a TODO with a reference to scss????
- inline styles
- there are a _ton_ of js functions in here, should be in a js file in `static`, and also the `console.log` statements should be cleaned up for production

## record_relationships.html
- has CSS in `<head>`
- `<script src="{% static 'js/editor/editor.relationships.adder.js' %}"></script>` YES

## redesign_base.html
~~
- there are ~two~ three versions of Bootstrap being loaded???
- inline styles
- `<ul class="nav">` should probably be a `nav` element
~~
- I am just going to rip this apart and use it as `base.html`

## redesign_citation.html
- has CSS in `<head>`
- inline styles
- labels should come before inputs for accessibility
- modal shouldn't have h5

## redesign_citations.html
- has CSS in `<head>`
- inline styles
- * the language "Choose a source" is confusing, can someone unpack this for me?*

## search_results.html
- loads Bootstrap again
- has CSS in `<head>`
- why are we building our own accordion? Bootstrap has one
- accordion script is jam-packed with `console.log` statements

## temp_home.html
?????

## Missing templates
- a useful 404 page
- what happens on js-heavy pages if a user has js turned off?
- sitemap.xml and robots.txt

# `static`
## `lib`
- there are _how many_ versions of Bootstrap here?
- why is there a SCSS directory in here? it should be a level up except that I'm 99.99999% sure it's just Bootstrap

## images
- not sure why we need the info and plus images when fontawesome provides those
- we can probably use an fa-spin instead of a gif
- the disa_favicon should be an .ico file

## css
- why is there an `img` directory in here?
- tabulator and tagify files should be in `lib`
- should be linted & prefixed
- organize files/partials using SMACSS?

# Other
- need to clean up `config/urls.py`
- are we not using the built in Django admin module?
- `base.html` needs skip links
- do we need a no-js fallback functionality? at least should provide an error if js fails
 