### Namespace symbol resolutions in controllers
Ez-on-rails will try to resolve symbols to namespaced resources using its namespaced prefixes.
If those are not found, the default variant without namespaces will be resolved.

For instance, if you have a model __Content::Article__, and you dont pass the id parameter to several actions, ez-on-rails will try to resolve the parameter __content_article_id__. If those is not found too, the parameter __article_id__ is expected to exist.