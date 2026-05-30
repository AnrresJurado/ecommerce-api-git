# COMANDOS GIT

Visualizar status de cambios 
```
git status
```

Incluir al Stage
```
git add .
git add archivo_especifico.py
```
Comprometer o seleccionar cambios para subir al repositorio remoto
```
git commit -m 'comentario'
```

Establecer Configuraciones básicas
```
 git config --global user.name "Francisco Higuera"
 git config --global user.email "prof.francisco.higuera@gmail.com"
 git config --global core.editor "code --wait"
 git config --global color.ui auto
 git config --global init.defaultBranch main
```
Consultar Configuraciones
```
 git config --list
 git config user.name
 git config user.email
```

Consultar Logs
```
 git log
 git log --oneline
 git log --oneline --graph --all
 git log --stat
 git log -p 
 git log -5
 git log --oneline -10
 git log --author="andrsflp68@hotmail.com"
 ### por fecha
 git log --after="2026-01-01"
 git log --before="2026-04-01"
 git log --after="2026-01-01" before="2026-04-01"
 git show 8cad26351851daaa0170a677724d590167236e6

```
Consultar commit específico
```
 git show 8cad26351851daaa0170a677724d590167236e6
 git show 8cad26351851daaa0170a677724d590167236e6 --name-only
 git show 8cad26351851daaa0170a677724d590167236e6 --stat
 git show 8cad26351851daaa0170a677724d590167236e6:services/order_service.py
 git ls-tree 8cad26351851daaa0170a677724d590167236e6
 git diff 8cad26351851daaa0170a677724d590167236e6 30d3300add0aab8995b73a7f17bd1840c45be52e
 
```

Modificar el ultimo commit
```
 git commit --amend -m "feat: modificado"
 git commit --amend -m "feat: modificado"
 
```