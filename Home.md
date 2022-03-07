Random list of stuff that could be done

## Content management

I'm considering keeping the site as primarily static (generated) content, with minimal client-side code providing dynamic functions.

Benefits:
* It's fast (everything is served by the server, minimal browser processing time, avoids the bloat of SPAs, avoids the processing time on the server, most of our content is likely to be the same for everyone)
* It's secure (the site itself is less likely to be a vector for an attack)
* It's stable (it's an S3 bucket and a managed CDN)
* It's elegant (complexity feels dumb)

Cons:
* No server-side per-user dynamic or customisable content
* We may find ourselves encountering more complexity when it comes to large data resources - what if we have 100 articles and we want to have a list of related articles by tag, for example? We may need to regenerate large numbers of pages for certain changes (e.g. changing a category name)
* I'm sure there are others but we'll come back to that

Does this make sense?

Design considerations:
* A headless CMS? Regenerate pages or site on publish via CI/CD?
* Lambda functions for any intelligence we need?
* Code commit also triggers site rebuild?
* ... ?

## The stack

The "no JavaScript on the client-side" rule is going to become restrictive pretty soon so we should consider what the next step is. How do we keep a "less is more" approach? What would be useful?