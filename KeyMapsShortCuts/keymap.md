# ⌨️ Atalhos do Zed

Atalhos configurados no **Zed** para desenvolvimento neste projeto (e em qualquer projeto, já que os arquivos de config são globais).

📁 Arquivos de configuração:

| Arquivo | Caminho (Windows) |
|---|---|
| Atalhos | `%APPDATA%\zed\keymap.json` |
| Tasks | `%APPDATA%\zed\tasks.json` |

---

## 🚀 Tasks por linguagem

| Atalho | Comando | O que faz |
|---|---|---|
| `ctrl + r` | `python3 $ZED_FILE` | Roda o arquivo Python atual |
| `ctrl + alt + r` | `cargo run -q` | Roda o projeto Rust (pasta `main`) |
| `ctrl + alt + f` | `freebuff` | **Liga o Freebuff** (assistente de IA) no terminal |
| `ctrl + alt + t` | `npx tsc --noEmit` | **Typecheck** do TypeScript (verifica erros de tipo, rápido) |
| `ctrl + alt + b` | `npm run build` | **Build** do projeto (`tsc -b && vite build`) |

> Todas as tasks rodam no painel inferior do Zed (reutilizam o terminal).

---

## 🔧 Edição

| Atalho | Ação |
|---|---|
| `ctrl + d` | Duplicar linha para baixo |
| `ctrl + shift + d` | Deletar linha |
| `ctrl + ↑` / `ctrl + ↓` | Mover linha para cima / baixo |
| `ctrl + /` | Comentar / descomentar |
| `ctrl + alt + l` | Formatar arquivo |
| `ctrl + shift + p` | Mostrar/esconder inlay hints |
| `ctrl + space` | Mostrar completions |
| `tab` | Aceitar edição prevista (edit prediction) |
| `ctrl + shift + l` *(padrão)* | Selecionar todas as ocorrências |
| `ctrl + alt + ↑ / ↓` *(padrão)* | Multi-cursor vertical |
| `ctrl + m` *(padrão)* | Ir para o parêntese/chave correspondente |

---

## 🧭 Navegação

| Atalho | Ação |
|---|---|
| `f12` / `ctrl + b` | Ir para a definição |
| `alt + f12` | Ir para a definição de tipo |
| `shift + f12` | Encontrar todas as referências |
| `f2` / `ctrl + shift + r` | Renomear símbolo |
| `alt + ←` / `alt + →` *(padrão)* | Voltar / avançar no histórico de navegação (ex: depois do `f12`) |
| `f8` / `shift + f8` *(padrão)* | Próximo / anterior erro ou aviso do LSP |
| `ctrl + shift + o` | Alternar outline (símbolos do arquivo) |

---

## 🗂️ Painéis e abas

| Atalho | Ação |
|---|---|
| `ctrl + 1` | Alternar painel esquerdo |
| `ctrl + 2` | Alternar painel direito |
| `ctrl + t` / `ctrl + j` | Alternar painel inferior (terminal) |
| `ctrl + shift + e` | Focar painel de arquivos (project panel) |
| `ctrl + shift + g` | Focar painel do git |
| `ctrl + p` | Paleta de arquivos |
| `ctrl + shift + p` | Paleta de comandos |
| `ctrl + shift + t` | **Reabrir aba fechada** |
| `ctrl + shift + n` | **Abrir novo terminal** |
| `ctrl + tab` *(padrão)* | Alternar entre abas recentes |
| `ctrl + w` *(padrão)* | Fechar aba |

---

## ✂️ Dividir painel

| Atalho | Ação |
|---|---|
| `ctrl + \` | Dividir painel à direita (código lado a lado) |
| `ctrl + shift + \` | Dividir painel embaixo (código em cima/embaixo) |

---

## 🐙 Git

| Atalho | Ação |
|---|---|
| `ctrl + alt + s` | Stage do hunk (trecho atual do diff) |
| `ctrl + alt + u` | Unstage do hunk |

> 💡 Dica: no painel do git (`ctrl + shift + g`), você vê os hunks e pode navegar entre eles.

---

## 🤖 IA / Agent

| Atalho | Ação |
|---|---|
| `ctrl + shift + a` | Nova thread de agente (claude-acp) |
| `ctrl + shift + c` | Focar/esconder painel do Agent |
| `ctrl + enter` *(padrão)* | Edição inline com o Agent |
| `ctrl + alt + f` | **Ligar o Freebuff** no terminal |

---

## 🖥️ Terminal

| Atalho | Ação |
|---|---|
| `ctrl + j` | Alternar painel do terminal |
| `ctrl + shift + c` | Copiar |
| `ctrl + shift + v` | Colar |
| `ctrl + l` *(padrão)* | Limpar terminal |

---

## ⚙️ Como alterar

Edite `%APPDATA%\zed\keymap.json` e `%APPDATA%\zed\tasks.json`. O Zed recarrega os arquivos automaticamente ao salvar.

Exemplo de como adicionar/alterar um atalho:

```json
{
    "context": "Workspace",
    "bindings": {
        "ctrl-alt-f": ["task::Spawn", { "task_name": "freebuff" }]
    }
}
```

Legenda: `ctrl-alt-f` = `Ctrl + Alt + F`, `ctrl-shift-t` = `Ctrl + Shift + T`, `ctrl-\\` = `Ctrl + \`.
