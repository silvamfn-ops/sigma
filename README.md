# SIGMA — Sistema Integrado de Gestão e Manutenção de Instalações (v1.1)

Protótipo funcional desenvolvido com identidade visual de intranet institucional para gestão interna de manutenção de instalações de um Comando de Força Policial, com fluxo restrito a **Supervisores**, **Secção de Logística** e **Técnicos Militares**.

## Funcionalidades Incluídas nesta Versão (v1.1)
- **Ambiente de Trabalho Institucional:** Painel com barra lateral, indicadores de destaque (Alertas Críticos, Ocorrências Urgentes e Intervenções em Curso), módulos operacionais, planta interativa do piso e tabela de últimas ocorrências.
- **Fluxo Operacional Completo:** Participação por Supervisores $\rightarrow$ Triagem e Atribuição pela Logística $\rightarrow$ Execução com Relatório Técnico e Foto "Depois" $\rightarrow$ Dupla Validação no local.
- **Plantas por Piso & Pinpoint:** Marcação direta na planta do piso ao registar ocorrências e possibilidade de carregar plantas reais (`PNG`, `JPG`, `SVG`).
- **2.º Ecrã Sincronizado (`?view=monitor`):** Painel sinóptico em tempo real para posto fixo de Logística com sincronização automática entre janelas e rotação opcional de pisos.
- **Etiquetas QR Code & Configuração JSON:** Gerador integrado por compartimento e exportação/importação de configuração para validação técnica.

## Como Alojar no GitHub Pages
1. Crie um repositório no seu GitHub (ex.: `sigma-manutencao`).
2. Carregue todos os ficheiros contidos neste `.zip` (`index.html`, `manifest.json`, `icon.svg`, `README.md`) para a raiz do repositório.
3. Aceda a **Settings > Pages**, selecione a branch `main` (pasta `/ (root)`) e clique em **Save**.
