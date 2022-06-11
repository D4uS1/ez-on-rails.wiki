# Partials
Ez-on-rails provides a set of partials you can use to render several reusable things in the backend.
For instance, the forms to update or create records that use the [render info](https://github.com/D4uS1/ez-on-rails/wiki/Render-Info) make use of the __shared/model_form__ partial.

The following sections describe the usage of some of this partials. Please note that not all partials are described in detail, because the many of them are used automaticly by the system.

If you want to see all partials and manipulate them, you can use the [ezviews generator](https://github.com/D4uS1/ez-on-rails/wiki/ezviews) to eject them. However this is not recommended.

## Simple tables
The partial __ez_on_rails/shared/table__ enables you to show simple tables.

It takes the two parameters __table\_header__ and __table\_rows__:
* __table\_header__ is an array of strings defining the headers of the table. 
* __table\_rows__ is an array of arrays of strings. The first layer of arrays describe the rows, the second one the columns of contents.

Example :
```
render partial: 'ez_on_rails/shared/table', 
       locals: {
         table_header: [ "Title", "Created at" ], 
         table_rows: [
           ["Article one", "2022-06-01"], 
           ["Article two", "2022-06-02"]
         ]
       }
```

This is a very simple way to show tables without additional functionality. They are thought to show static content.
If you want to have more flexibility like eg. the possibility to select items from the table and process actions on them, have a look at enhanced tables that are described in the next section.

## Enhanced tables
The partial __ez_on_rails/shared/enhanced_table__ shows a table having additional configurable functionality, like actions that can be performed on selected table items.

Therefore each item of the table gets a checkbox as first column that makes the items selectable, including a checkbox in the header to select all table items at once.

The actions you define that are processable for the selected items are displayed as buttons beyond the table.
If a user clicks one of this buttons, an action will be called and the selected items will be passed to the action.

For example, the index views that are generated using the [ezscaff](https://github.com/D4uS1/ez-on-rails/wiki/ezscaff) generator make use of the enhanced table. The button to destroy the selected items is one of this described action buttons.

The partial expects the following parameters:
* __:table_id__ - a string that is used to identify the table. This is optional, but if you want to use many ehanced tables on one page, you need to specify it.
* __:table\_header__ - a hash that defines the header, having the following attributes
  * __:cols__ - an array of hashes defining the header columns. Each have has the following attributes
    * __:content__ - the column title string
    * __:col_class__ - an optional string of additional css classes that are passed to the th element of the column
* __:table\_rows__ - an array of hashes to describe the content rows, every hash has the following attributes
  * __:id__ - the id of the row, needed if your table is selectable. The actions make use of this id to identify the row.
  * __:cols__ - an array of hashes having the columns contents. The hases have the following attributes:
    * __:content__ - The content of the cell as string
    * __:col_class__ - an optional string of additional css classes that are passed to the td element of the cell
  * __:data__ - a hash of key value pairs holding data that is passed to the actions.
* __:selectable__ - a hash holding info about the possibilities of performable actions to selected items. If this hash is given, the table is mentioned as selectable and the checkboxes will be rendered. The has has the following attributes:
  * __:actions__ - an array of hashes holding the info about the actions that can be performed on the selected items. For every given action a button beyond the table will be rendered. Every hash has the following attributes
    * __:label__ - the label of the action button
    * __:type__ - the bootstrap type of the button, only used for styling (eg. primary, secondary, success, ...)
    * __:target__ - the url that is called if the user clicks the button. If the user clicks the button, the selected items will be passed as parameters to this url. This url is interpreted using _url_for_, hence you can pass any rails conform url. The section [enhanced table actions](### Enhanced table actions) section shows you how you can implement the action behind the button on the rails side.
    * __:method__ - the method used for the url
    * __:onclick__ - can be used instead of the url, to perform a javascript action on button click. The function must get one parameter holding the selected items. It must be placed in the document ($). The selected items parameter holds an array of json objects, where each json object describes one selection. The json object holds the "id" and "data" attributes, where "id" is the previously defined id of the selected row and "data" is the json object of data that was defined in the data attributes of the row.
    * __:confirm__ - can be a boolean, string or hash to enable a confirmation the user has to accept before the action is performed. The boolean enables the default confirm message. If you pass a string, the message will be replaced. If you pass a hash, it must have the following attributes.
      * __:title__ - the title of the onfirmation box
      * __:message__ - the message shown in the confirmation box
      * __:label_yes__ - the label of the button to confirm the action
      * __:label_no__ - the label of the button to cancel the action

If you want to use the enhanced_table using a scaffold, you can make use of the enhanced table helpers, that are described in [this section]( ### Enhanced table helpers). 

Lets have a look at an example:
```
render partial: 'ez_on_rails/shared/enhanced_table', 
       locals: {
         table_header: {
           cols: [
             { content: 'Title', col_class: 'title-header' },
             { content: 'Created at' }
           ]
         }, 
         table_rows: [
           {
             id: Article.first.id,
             cols: [
               { content: Article.first.title, col_class: 'title-cell' },
               { content: Article.first.created_at.to_s }
             ],
             data: {
               record_type: Article.to_s,
               record_id: Article.first.id
             }
           },
           ...
         ],
         selectable: {
           actions: [
             {
               label: 'Approve',
               type: 'primary',
               target: approve_articles_path,
               method: 'post',
               confirm: {
                 title: 'Please confirm',
                 message: 'Do you really want to approve the selected artiles?',
                 label_yes: 'Yes, they are great',
                 label_no: 'Nononononono, it was just a missclick'
               }
             },
             ...
           ]
         }
       }
```

### Enhanced table helpers
There are two helper methods given by the __EzOnRails::EzScaffHelper__ you can use to render lists of records of models that were generated using the [ezscaff generator](https://github.com/D4uS1/ez-on-rails/wiki/ezscaff).

* _get_table_headers_ takes the model class as first parameter. The [render_info](https://github.com/D4uS1/ez-on-rails/wiki/Render-Info) is passed as second parameter and builds the header row for the model list. The third parameter is a hash having additional options for the view. This hash can have the following attributes
  * print_show: true - prints a header cell of the col that holds the links to the show action of each resource
  * print_edit: true - prints a header cell of the col that holds the links to the edit action of each resource
  * print_destroy: true - prints a header cell of the col that holds the links to the destroy action of each resource
  * print_controls: true - prints the header cells for cols holding the show, edit and destroy links for each resource
* _get_table_rows_ takes as first parameter the collection of records that should be listed in the table. The second parameter is the [render_info](https://github.com/D4uS1/ez-on-rails/wiki/Render-Info) of the model. The third parameter is a hash having additional options for the view. The hash can have the following attributes:
  * print_show: true - prints the cell that holds the link to the show action of the resource
  * print_edit: true - prints the cell that holds the link to the edit action of the resource
  * print_destroy: true - prints the cell that holds the link to the destroy action of the resource
  * print_controls: true - prints the cells that hold the links to the show, edit and destroy actions of the resource
  * search_params: the [ransack](https://github.com/activerecord-hackery/ransack) search params if you use a search form to filter the displayed items in the table. This is passed to the destroy link, hence if the user destroys a record, he will keep the filtered results after the destroy.

```
render partial: 'ez_on_rails/shared/enhanced_table', 
       locals: {
         table_header: get_table_headers(Article, render_info_article, { print_controls: true }),
         table_rows: get_table_rows(Article.all, render_info_article, { print_controls: true }))
       }
```

### Enhanced table actions
The following part of the readme is written in german. I will translate this in the near future :).
Für die Selections existiert der Helper __EzOnRails::EzAjaxHelper__ zur interpretation von Parametern die mittels Ajax übermiottelt wurden.
Dieser wird im __EzOnRails::ResourceController__ eingefügt. Er kann aber auch ohne Resource mittels include genutzt werden.
Dazu später mehr im Abschnitt __Enhanced Table actions__.

Die Selektierung kann auch über die angabe des selectable vom index_partial heraus geschehen.

Wählt der Benutzer eine Reihe von Zeilen aus einer Enhanced Table aus und führt eine der actions aus, die als selectable übergeben wurden,
so stehen innerhalb der Action die der Benutzer ausführt einige Helper Methoden zur Verfügung um die Ausführung zu vereinfachen.

Die Methode _enhanced_table_selections_action_ übernimmt einen Block, der wiederum die Parameter __selected_ids__ und __selected_data__ übernimmt.
Dabei ist __selected_ids__ ein Array von ids die der Benutzer ausgewählt hat und __selected_data__ ein Hash, dessen Schlüssel die ids sind. Die Werte des
Hashes sind Daten die im DOM unter den data Attribute der Zeile verfügbar waren. Unter anderem auch die ID und der Typ des Objekts.
Die Methode wird nun den übergebenen Block ausführen und anschließend einen redirect zur index action ausführen.
Soll der Redirect woanders hin stattfinden, muss dieser als Parameter übergeben werden.
Beispiel:
```
...
# POST /somethings/my_custom_selection_action
def my_custom_selection_action
  enhanced_table_selections_action do |selected_ids, _selected_data|
    puts 'hello world and get back to index'
  end
end
...
```

Um die Daten für die selections direkt zu erhalten existiert die Methode _enhanced_table_selections(params)_ um die Parameter des requests zu interpretieren.
Die Methode gibt die ausgewählten Elemente als Liste zurück. Diese sollte aber nur nötig sind, wenn die zuvor genannte Methode nicht genommen werden kann.



