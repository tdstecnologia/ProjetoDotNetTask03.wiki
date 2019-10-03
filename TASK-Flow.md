### Task Flow

Para iniciar o desenvolvimento da task
```
git checkout develop
git pull --rebase
git checkout -b task-x
```

Padrão de commit
```
git commit -m"[task-x] - Título da task"
```

Após a conclusão da task
```
git checkout develop 
git pull --rebase 
git checkout task-x 
git rebase develop
```

Enviar para o repositório
```
git push origin task-x
```
