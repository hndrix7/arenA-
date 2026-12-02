# Julia: telas (front-end)

Seu pacote tem a pasta `backend/src/main/resources/static/`, que é **a versão oficial das telas** (o Spring serve as telas a partir dela).

**O que foi corrigido nas suas telas:**
| Arquivo | Correção |
|---|---|
| `index.html` | A linha `<script src=”js/script.js”>` usava aspas curvas (”) e apontava para um arquivo que não existe. A linha foi removida. |
| `css/gerenciar-atletas.css` | **Criado.** O `gerenciar-atletas.html` usava esse CSS, mas ele não existia (a tela abria sem estilo). Segue o mesmo padrão do `gerenciar-equipes.css`. |
| `css/base.css` | Adicionada a variável `--verde`. Ela era usada no hover dos botões em 4 CSS, mas não estava definida. |
| `js/criar-campeonato.js` | Agora mostra a **mensagem de erro que vem da API** (ex.: "A data de término não pode ser antes da data de início.") e volta para o login se a sessão expirou (401). |

Nada de layout foi alterado.

**Atenção:** a API não aceita criar campeonato já "Em Andamento" ou "Encerrado" (todo campeonato começa com inscrições abertas e muda de status depois). Se escolherem essas opções, aparece uma mensagem explicando. Vale deixar só "Inscrições Abertas" no select de status.

## Passo a passo no Git

```bash
cd <pasta-do-repositorio>
git checkout main
git pull
git checkout -b feature/telas-corrigidas
```

1. Copie a pasta `backend/src/main/resources/static/` do pacote para o mesmo caminho no repositório, **substituindo** os arquivos.
2. Apague a **cópia antiga das telas na raiz** do repositório. Hoje elas estão duplicadas, e a da raiz está desatualizada (o `criar-campeonato.html` da raiz nem chama o JS). Apague também o `.vscode/launch.json`, que aponta para uma pasta do seu computador (`C:/Users/SAMSUNG/...`).

```bash
git rm -r --ignore-unmatch *.html css js assets .vscode backend/src/main/resources/static/.vscode backend/src/main/resources/static/README.md
git add backend/src/main/resources/static
git commit -m "front: corrige script quebrado no login, CSS de atletas e mensagens de erro da API"
git push -u origin feature/telas-corrigidas
```

> Confira com `git status` antes do commit: só pode sumir a cópia **da raiz**. A pasta `backend/src/main/resources/static` tem que continuar lá.

3. Abra o Pull Request para a `main`.

**Ordem combinada:** o seu PR é o **segundo** (depois do Marcos, antes do back-end).

## Para a integração (próxima etapa)

No README principal, a seção **"11. Integração com o front"** tem a tabela de **qual tela chama qual endpoint**, um exemplo de `fetch` e como tratar os erros. Para testar as telas, abra sempre pelo `http://localhost:8080/index.html` (com o back-end rodando), e não pelo arquivo direto ou pelo Live Server. Se preferir o Live Server, a API já libera a porta 5500.
