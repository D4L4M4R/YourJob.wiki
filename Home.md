Mi jefe me pide lo siguiente pero no sé qué tengo que hacer ni dónde:
Sanitize the content using Microsoft.Security.Application HtmlEncode

Además, a la hora de mostrar el contenido así:

    <div class="row">
      <div class="col-12">
        <div style="white-space: pre-wrap;">
          {{note.content}}
        </div>
      </div>
    </div>

Me aparecen los símbolos html en vez de aparecer formateado. Por ejemplo:

<p><strong>Abra&nbsp;cadabra</strong>&nbsp;pata&nbsp;de&nbsp;<em>cabra</em>.</p><p>Beeeeeee</p>