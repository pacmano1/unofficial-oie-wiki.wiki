# This wiki has been retired

Its contents have moved to the official Open Integration Engine documentation:

## **[docs.openintegrationengine.org](https://docs.openintegrationengine.org/)**

Nothing further is maintained here.

## Why

This wiki was written quickly and large parts of it were wrong. A later review
checked every code sample on the migrated pages against the engine source and
found defects in 14 of 38 JavaScript samples, clustered exactly where a newcomer
copies first: database connections that leak on any error path, logging written
per message with no channel name, two samples writing patient data to the server
log at the shipped level, and configuration blocks that fail silently when
pasted because a trailing `#` becomes part of the value.

Those pages have been corrected and now live on the documentation site, where
changes are reviewed before they ship. Leaving the originals here, findable by
search and indistinguishable from good documentation, was the worse option.

## Finding a page

Use the search on the documentation site. Every page that was here has a
counterpart there under **Documentation**, though some names changed:
Message Processing is now Message Lifecycle, Installation Guide is Installation,
Quick Start Tutorial is Getting Started, Administrator GUI is Accessing the
Administrator, and Plugins and Extensions is the Plugin Guide.

The migration is still landing, so a page may reach the site shortly after this
notice does.

## Contributing

The documentation is a repository like any other:
[openintegrationengine/docs-website](https://github.com/OpenIntegrationEngine/docs-website).
Corrections go through a pull request. If you know something on the site is
wrong and would rather not write the fix,
[open an issue](https://github.com/OpenIntegrationEngine/docs-website/issues).

## History

Nothing is deleted. Every version of every page that was here remains in this
wiki's git history and can be recovered with `git log` and `git show`.
