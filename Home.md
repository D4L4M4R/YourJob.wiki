Si estás seguro de que quieres borrar esas ramas, aunque no estén fusionadas con main o develop, ejecuta esto:

git fetch -p; git branch -vv | Select-String '\[origin/.*: gone\]' | ForEach-Object { ($_ -replace '^\*?\s+', '') -replace '\s+.*', '' } | % { git branch -D $_ }

Este comando:

Forzará el borrado de las ramas locales que ya no tienen remoto.

No pedirá confirmación.

Solo eliminará las que estén marcadas como gone.