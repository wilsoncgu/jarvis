# JARVIS - Instalador v8

Instalador automático do ambiente JARVIS para Windows.

## O que o instalador faz

1. **Git** — instala via winget se não estiver presente
2. **Node.js LTS** — instala via winget se não estiver presente
3. **Python 3.12** — instala e configura pacotes necessários (`pyautogui`, `mss`, `Pillow`, etc.)
4. **Claude CLI** — instala o cliente oficial da Anthropic
5. **Autenticação** — guia o login no Claude
6. **Obsidian** — instala e registra o vault do projeto
7. **Dependências Node.js** — executa `npm install` no projeto
8. **Verificação** — confirma que todos os componentes estão funcionando

## Pré-requisitos

- Windows 10 ou superior
- `winget` disponível (App Installer da Microsoft Store)
- Executar como **Administrador**

## Como usar

1. Clique com o botão direito em `INSTALAR-JARVIS-v8.bat`
2. Selecione **Executar como administrador**
3. Siga as instruções na tela

Ao final da instalação, o JARVIS inicia automaticamente em `http://localhost:3000`.

## Logs

O instalador gera `install-log.txt` na mesma pasta com timestamps de cada etapa.
