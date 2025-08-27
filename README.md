# 📌 Guia de Boas Práticas para Commits (Git)

## 🎯 Objetivo
Manter um histórico de commits claro, padronizado e rastreável, facilitando a colaboração e revisão de código.

---

## ✅ Estrutura da Mensagem
A mensagem deve seguir o formato:

```
<tipo>(<escopo opcional>): <descrição curta>
```

**Exemplo:**
```
feat(auth): adiciona fluxo de refresh token
```

---

## 🔑 Tipos de Commits
Use os seguintes prefixos:

- **feat** → nova funcionalidade  
- **fix** → correção de bug  
- **docs** → alterações de documentação  
- **style** → formatação (espaços, indentação, ponto e vírgula, sem impacto funcional)  
- **refactor** → refatoração de código (sem mudar comportamento)  
- **perf** → melhorias de performance  
- **test** → inclusão ou ajuste de testes  
- **build** → mudanças em build, dependências, CI/CD  
- **chore** → tarefas auxiliares (scripts, configs, etc.)  

---

## 📍 Escopo (Opcional)
Use para indicar a área afetada:

```
feat(user): adiciona endpoint de atualização de perfil
fix(cart): corrige cálculo de desconto progressivo
```

---

## 🖊️ Estilo da Mensagem
Use **modo imperativo** (ação):

- ✅ “adiciona validação de email”  
- ❌ “adicionando validação de email”  

**Título**: até **72 caracteres**  
**Descrição detalhada** (opcional, após uma linha em branco)  

**Exemplo:**
```
fix(order): corrige cálculo de frete grátis

O cálculo considerava valor líquido em vez do bruto.
Agora o frete grátis só é aplicado quando o valor total > R$ 100.
```

---

## 🔗 Referência a Issues
Sempre que possível, vincule ao número da issue/tarefa:

```
fix(login): corrige bug no fluxo OAuth2 (#123)
```

---

## 📏 Boas Práticas
- **Commits pequenos e atômicos** → uma mudança lógica por commit.  
- **Commits frequentes** → evite “pacotões” difíceis de revisar.  
- **Histórico limpo** → use `git rebase -i` para organizar antes de abrir PR.  

---

## 🚀 Exemplos de Histórico Ideal
```
feat(user): adiciona cadastro de usuário com validação
fix(auth): corrige erro ao gerar token JWT
docs(readme): atualiza instruções de setup
refactor(order): simplifica lógica de cálculo de impostos
test(user): adiciona testes unitários para serviço de cadastro
```
