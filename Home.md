Lo que no consigo es que se muestren los textos en color:

    <div class="row">
      <div class="col-12">
        <div class="ql-container ql-bubble">
          <div [innerHTML]="note.content">
          </div>
        </div>
      </div>
    </div>

En el nodo styles de angular.json he añadido esto:

              "node_modules/quill/dist/quill.core.css",
              "node_modules/quill/dist/quill.bubble.css",
              "node_modules/quill/dist/quill.snow.css"

¿Qué me falta?