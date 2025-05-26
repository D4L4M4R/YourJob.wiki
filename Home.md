Sanitize the content using Microsoft.Security.Application HtmlEncode


C:\Projects\Omega-Console-Ang\src\app\campaign-modification\notes-modification\notes-orchestrator\note-edit\note-edit.component.ts


@Component({
  selector: 'pm-note-edit',
  templateUrl: './note-edit.component.html',
  styleUrls: ['./note-edit.component.css',
    "./node_modules/quill/dist/quill.core.css",
              "./node_modules/quill/dist/quill.bubble.css",
              "./node_modules/quill/dist/quill.snow.css",
              "./node_modules/quill-emoji/dist/quill-emoji.css",
              "./node_modules/quill-mention/dist/quill.mention.min.css",
  ]
})
export class NoteEditComponent extends ComponentBase implements OnInit, OnDestroy {