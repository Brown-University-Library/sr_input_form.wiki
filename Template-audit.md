# new_flow_stuff
????
- are we committed to bootstrap?
- upgrade to FontAwesome 6?
- has CSS in `<head>`
- inline styles???

# base.html
- has CSS in `<head>`
- uses absolute, not relative units
- we might want to reconsider using jQuery; Bootstrap 5 is designed to be used without jQuery
- maybe reconsider if/else flow of `{% if user_is_authenticated %} `in header -- start with assumption of anonymous user, else authenticated? might be more concise

# browse.html
- has CSS in `<head>`
- what on _earth_ are the 25 empty `.slickgrid` declarations for?

# browse_login.html
- loads an old version of Bootstrap?
- has CSS in `<head>`
- has a delete block TODO in HTML

# browse_tabulator.html
- oh we're so close to using SASS partials with this page-specific CSS file link!
- okay we gotta have a master list of these libraries and what they're for
- please do not start your open-on-load modal with an h5, you're making the screenreaders cry
- do not love the hotlinked images, makes us dependent on external resources in a non-CDN way
- footer acknowledgements should be a template, it's been used at least twice so far

# denormalized_document.html
- I definitely need a human to explain this to me

# document_edit.html
- has CSS in `<head>`
- there are a _ton_ of js functions in here, why are they not in a specific js file in the `static` directory?

# document_index.html
- has CSS in `<head>`

# editor.html
- this is ...javascript. entirely javascript.

# entrant_edit.html
- has CSS in `<head>`
- I don't love the use of `<span>` -- they're semantically meaningless, and we want to make sure this is screenreader-friendly
- again, a lot of js in this template

# login_form.html
- has CSS in `<head>`
- I love the class name `.please_shib`
