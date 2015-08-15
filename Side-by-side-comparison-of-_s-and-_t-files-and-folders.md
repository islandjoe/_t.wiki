On the left is the WP-native underscores (_s) with its folder structure and supporting files. On the right is the the Timber-enabled timbers (_t) with its folder structure and supporting files slightly different from _s, but not by much.
[[images/mapping.png]]

### template-parts ###
By default, `Timber` has its view (as in the V in MVC) in a templates file folder named _views_. But rather than sticking with the Timber way of naming things, I want to go the path of least resistance. Since `_s` has already a similar templates file folder in _template-parts_, I'm going to stick the Timber template files there too, in that way, there would be less moving parts.

### timber.php ###
`_s` has defined some extra (and extended) functions in a couple of files in the _inc_ directory. These are functions related to all things `_s`, but instead of mixing our `_t` related functions there, we create this separate file (timber.php) so that everything is compartmentalized and modular.