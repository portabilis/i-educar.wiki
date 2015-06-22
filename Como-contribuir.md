# Como contribuir

## Solicitar a correção de um problema ou melhoria

Para solicitar uma correção de um problema ou melhoria, cadastre uma issue neste repositório com a seguinte estrutura:

### Escopo
**MENU:** Nesta seção deve ser apontado qual o menu no sistema deve ser realizada a alteração.

**PROBLEMA:** Nesta seção deve ser colocado uma descrição do problema ou necessidade.

**SOLUÇÃO:** Solução proposta para resolver o problema/atender a necessidade.

**OBSERVAÇÕES:** Observações em geral sobre o problema apontado.

Exemplo:
```
MENU:
i-Educar - Escola > Cadastro > Turma > Cadastrar

PROBLEMA:
No cadastro de turmas, ao selecionar a opção Multi-seriada, todas as séries aparecem para seleção, quando deveria ser somente as da escola e curso selecionado.

SOLUÇÃO:
Modificar para que exiba somente as séries cadastradas para aquela escola naquele mesmo curso, quando utilizado a opção Multi-seriada.

OBSERVAÇÕES:
Não se aplica.
```

### Labels

**bug:** Usado quando a issue reporta algum erro, seja de análise ou da aplicação.

**novidade:** Usado quando a issue reporta uma nova funcionalidade que até então ainda não existia, nova funcionalidade pode ser um novo cadastro / processo, ou uma nova funcionalidade (como um campo ou pesquisa ou validação, etc...) em um cadastro / processo existente.

**melhoria:** Usado quando a issue reporta uma melhoria de alguma funcionalidade existente (ex: em um cadastro ou processo, ou em um campo existente em alguma funcionalidade).

## Implementar a solução de um problema/necessidade relatado

1. Realize um fork do repositório `portabilis/ieducar`.
2. Realize um clone do repositório forkado.
3. Faça as alterações localmente e suba essas alterações para o repositório forkado através de um commit.
4. Realize um pull-request para o repositório `portabilis/ieducar`, mencionando issues que serão resolvidas pela implementação.