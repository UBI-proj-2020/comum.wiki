

### Carregamento de um ficheiro para um repositório
Neste caso é criado um ficheiro README.md com conteúdo "# comum", que depois é carregado para o repositorio UBI-proj-2020/comum
```
echo "# comum" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/UBI-proj-2020/comum.git
git push -u origin master
```

### Repositorio ja existente, onde queremos adicionar novas coisas
Se o repositorio já existe e já tem ficheiros e queremos atualizar, usar o comando

```
git add helloWorld
git commit -m "bla bla bla"
git push -u origin master
```
### Repositorio ja existente, onde queremos atualizar coisas existentes

```
git commit -m "bla bla bla"
git push -u origin master
```

### se repositorio mudar de link, usar:
```git remote set-url origin https://github.com/UBI-proj-2020/comum.git
git pull origin master
```
### Pull
Antes de fazer pull. fazer sempre commit, para comparar diferenças entre remoto e local

# Questões
- devemos executar ```git init``` sempre, quando actualizamos quando já temos uma pasta .git?
