# Layout
The ez-on-rails [administration backend](https://github.com/D4uS1/ez-on-rails/wiki/Administration-Area) provides views to manage the data of your application and administrate it without the need to manipulate the database directly.

You have a large set of possibilities to create your own backend application here, by either changing the default layout appearance or using the [partials](https://github.com/D4uS1/ez-on-rails/wiki/Partials).

Every section of this pages describes how you can adjust the appearance of your page or what mechanics ez-on-rails provides to create your own custom pages.

## Titles and subtitles
The ez-on-rails layout renders a title and subtitle for every page, if it is given.
You can either set them as instance variables __@title__ and __@subtitle__ or can pass the variables directly to the partial _shared/title_.
 
Example for setting the title and subtitle using instance variables:
```
class ArticlesController < EzOnRails::ResourceController
  ...

  def publish
    @title = 'Articles'
    @subtitle = 'Publish the article.'
    ...
  end
end
```

Example for calling the partial and passing as instance variables from the view (in slim):
```
= render partial: 'shared/title', locals: {\
  title: 'Articles', 
  subtitle: 'Publish the article.'\
}
```

We recommend to use the same title for every action in the controller. This makes the user feel to be in some category of possible actions.
The _EzOnRails::ApplicationController_ provides a __set_title__ method that is called before every action. Every controller in ez-on-rails inherits from this controller. Hence, you can override the method to set the title without the need to copy and paste the code.

```
class ArticlesController < EzOnRails::ResourceController 
  ...

  def publish
    @subtitle = 'Publish the article'
    ...
  end

  def unpublish
    @subtitle = 'Unpublish the article'
    ...
  end
  
  protected
  
  def set_title
      @title = 'Articles'
  end
end
```

## Breadcrumbs
Ez-on-rails uses [loaf](https://github.com/piotrmurach/loaf) to show breadcrumbs.
The partial _shared/breadcrumbs.html.erb_ is included by the layout, hence if you define breadcrumbs, they will be rendered.

You are able to define breadcrumbs in the controller and the action.

```
class ArticlesController < EzOnRails::ResourceController
  breadcrumb 'Articles', :articles_path, only: [:show]
  ...

  def show
    breadcrumb @category.title, article_path(@article)
  end
end
```

The breadcrumbs make use of the inheritance of the controllers to determine the path that is shown.

Since every controller inherits from the __ApplicationController__ at the end, see the following example:
```
class ApplicationController < ActionController::Base
  breadcrumb 'Home', :root_path
end
```

if the articles show action is called now, the breadcrumb will be shown as Home -> Articles -> show.

Tip: Use before_action to create the breadcrumb entries.
Note that the EzOnRails::ResourceController already make use of this pattern. If you generated a resource using the [ezscaff](https://github.com/D4uS1/ez-on-rails/wiki/ezscaff) generator, you can change the content of the generated methods to change the breadcrumbs.

```
class ArticlesController < EzOnRails::ResourceController
  before_action :breadcrumb_articles
  ...

  def show
    breadcrumb @category.title, article_path(@article)
  end
  
  protected 
  
  def breadcrumb_articles
    breadcrumb 'Articles', :articles_path, only: [:show]
  end
end
```

## Rechte und Linke sidebar benutzen
Das Standard-Layout hat 3 Inhaltsbereiche. Eine linke Sidebar, den Hauptbereich und eine rechte Sidebar.
Der Hauptbereich wird wie üblich direkt über die views gerendert.
Wenn etwas in den anderen Bereichen angezeigt werden soll, kann dies mittels __content\_for__ geschehen.

```
- content_for :sidebar_left
  = render partial: 'shared/something_left'
  
= render partial: 'shared/something_main'

- content_for :siedbar_right
  = render partial: 'shared/something_right'
```
Wenn die linke oder die Rechte sidebar nicht übergeben werden, werden diese auch nicht dargestellt, sodass mehr Platz für den
Hauptinhalt bleibt. Sollte dieses Verhalten nicht gewünscht sein, muss das Layout angepasst werden.

The following parts of the article are written in german. I will translate them soon.

## Modals (Dialoge)
EzOnRails liefert die Möglichkeit Dialoge im Bootstrap Design (Modals) mit Helpern anzuzeigen.
Die Modals sind in den Partials __shared/modals/\_modal__, __shared/modals/\_ok__ und __shared/modasl/\_yes_no__.
Außerdem gibt es das Modal _shared/modals/\_model\_form_, welches ermöglicht ein Formular für eine Resource in einem Dialog anzuzeigen.

Sie sollten aber eher über die Helper aufgerufen werden.
```
= modal_yes_no 'Frage', 'Ist das nicht schön einfach?', 'http://yes.com', label_yes: 'Ohja', label_no: 'Naja'
= modal_ok 'Hinweis', 'Cooler Hinweis!', 'http://ok.com', label_ok: 'Okay'
= modal_model_form('Test erstellen',
                      {
                        render_info: render_info_test,
                        obj: Test.new
                      },
                      {
                        id: 'test_form'
                      }
                      )
= modal 'Benutzerdefiniert', 'HaaTeeEmmEll', [{buttons}]

```
Das erste Beispiel zeigt einen Ja-Nein Dialog.
Dabei ist der erste Parameter der Titel des Dialogs und  der zweite der Inhalt (kann auch HTML sein).
Der dritte Parameter definiert ein Ziel, welches angesteuert wird, wenn der Ja Knopf gedrückt wird.
Dieses Ziel kann jede Art von Link sein, die rails link_to Helper auch versteht.
Danach folgt die ID. Über die ID kann der Dialog oder dessen Buttons im JavaScript angesprochen werden.
Die Buttons haben die id #{id}_button_yes und #{id}_button_no. Anschließend folgen die Titel der Buttons für
Ja und Nein.
Bis auf den Titel und den Inhalt sind alle Parameter optional.

Das zweite Beispiel ist ein OK Hinweis nach dem gleichen Schema wie zuvor.

Das dritte Beispiel ist ein model_form zum erstellen oder Bearbeiten eines ActiveRecords in einem Dialog.

Das vierte Beispiel ist ein benutzerdefinierter modaler Dialog.
Der erste Parameter ist hier der Titel, der zweite der Inhalt und der dritte ein Array von Buttons.
Die Buttons sind Hashes mit Button Informationen.
Diese müssen / können beinhalten:
* :id die ID des Buttons.
* :label der angezeigte Titel.
* :type der Bootstrap Typ, normalerweise primary oder secondary.
+ :method :get, :post, ... wenn ein target übergenen wurde
* :target link_to kompatibles Ziel.

WICHTIG: Die Helper binden die Buttons nur in der View ein. Um sie aufzurufen kann entweder JavaScript oder 
Bootstrap HTML benutzt werden.
Beispiel:
```
<button type="button" class="btn btn-primary" data-toggle="modal" data-target="#frage">
  Anzeigen
</button>
```
Natürlich gibt es dafür auch einen Helper.
```
= target_modal_button('Modal aufrufen', 'modal_id')
```
Beim Klick auf den Button wird der Dialog nun angezeigt.
data-target definiert hier die ID des Dialogs.
Die default IDs, falls sie nicht angegeben werden sind ok oder yes_no.


### Teile des Layouts ausblenden
Der ezapp Generator erstellt eine Datei __helpers/ez_on_rails/layout_toggle_helper.rb__.
Über das hier befindliche Modul können Teile des Layouts ausgeblendet werden, indem die Rückgabewerte der entsprechenden
Methoden geändert werden.

### Designanpassungen
Der ezapp Generator erstellt eine Datei __helpers/ez_on_rails/layout_helper.rb__.
Die Rückgabewerte der hier vorhandenen Methoden bestimmen Teile des Designs wie Beispielswiese
die Farbgebung. Diese können hier angepasst werden.

### Logo Ausblenden oder ändern
Das Logo ist Optional. Man kann es also einfach entfernen wenn man möchte.
Das Logo kann auch einfach ersetzt werden wenn man möchte.



