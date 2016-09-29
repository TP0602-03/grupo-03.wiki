#Git Workflow

Para el workflow del repositorio nos basamos la modalidad explicada aqui: http://nvie.com/posts/a-successful-git-branching-model/

Básicamente utilizamos la branch principal(master) solo para releases estables.
El trabajo se realiza siempre sobre el branch develop. Si se quiere agregar alguna nueva funcionalidad o corregir algún error, se abre un branch nuevo desde develop y se trabaja sobre el.
Al momento de integrar todo, primero se mergea sobre develop y si el build es positivo, se vuelve a mergear esa rama sobre master, asegurándose que el estado de la misma siempre sea estable.

