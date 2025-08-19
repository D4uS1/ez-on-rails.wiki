# Search all field
It is possible to show a field in a search form  to search in multiple fields at once.
You just habe to pass some flags to the partials and have to declare the fields you want to have searchable that way in the __render_info__.

## 1. Set flags to partials
If you pass the __print_search_all_field__ flag to the search_form, the field will be rendered.

```
= render partial: 'ez_on_rails/shared/search_form', locals: {\
    ...
    print_search_all_field: true,
    ...
  }
```

Note that this also works for the index partial, where the search form is rendered inside. But in that case you must also pass the __print_search_form__ flag.

```
= render partial: 'ez_on_rails/shared/index', locals: {\
    ...
    print_search_form: true,
    print_search_all_field: true
    ...
  }
```

## 2. Declare fields in render info
You must declare the fields that should be searchable by the field by passing the __search_all__ flag.

```
def render_info_article
  {
    title: {
      label: Article.human_attribute_name(:title),
      search_all: true
    },
    author: {
      label: Article.human_attribute_name(:author),
      search_all: true
    },
    ...
  }
end
```

## 3. Some notes and hints
The search is a "contains" and not "equals" search.

It only works for field types that make sense with the "contains" search, like strings. Note that for instance this will not work for integer fields.