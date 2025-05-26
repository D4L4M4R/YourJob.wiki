Esto es lo que está en el editor:

<div class="ql-editor" contenteditable="true" data-placeholder="Insert text here ..."><p><strong>Abra cadabra</strong> <u style="color: rgb(230, 0, 0);">pata</u> de <em>cabra</em>.</p><p>Beeeeeee</p><p>Muuuu</p><p><br></p><p>uuuuu</p></div>

y esto es lo que muestra en el div

        <div class="ql-container ql-bubble">
          <div class="ql-editor" [innerHTML]="note.content">
          </div>
        </div>

<div _ngcontent-ng-c1130104392="" class="ql-editor"><p><strong>Abra&nbsp;cadabra</strong>&nbsp;<u>pata</u>&nbsp;de&nbsp;<em>cabra</em>.</p><p>Beeeeeee</p><p>Muuuu</p><p></p><p>uuuuu</p></div>