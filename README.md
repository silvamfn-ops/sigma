# SIGMA — Sistema Integrado de Gestão e Manutenção de Instalações (v1.0)

Protótipo funcional desenvolvido para gestão interna de manutenção de instalações de um Comando de Força Policial, com fluxo restrito a **Supervisores**, **Secção de Logística** e **Técnicos Militares**.

## Funcionalidades Incluídas nesta Versão (v1.0)
- **Fluxo Operacional Completo:** Participação por Supervisores $\rightarrow$ Triagem e Atribuição pela Logística $\rightarrow$ Execução com Relatório Técnico e Foto "Depois" $\rightarrow$ Dupla Validação no local.
- **Plantas por Piso & Pinpoint:** Marcação direta na planta do piso ao registar ocorrências e possibilidade de carregar plantas reais (`PNG`, `JPG`, `SVG`).
- **2.º Ecrã Sincronizado (`?view=monitor`):** Painel sinóptico em tempo real para posto fixo de Logística com sincronização automática entre janelas e rotação opcional de pisos.
- **Etiquetas QR Code:** Gerador integrado por compartimento/sala técnica pronto a imprimir.
- **Configuração Dinâmica & Exportação JSON:** Permite ajustar pisos, compartimentos, especialidades e efetivo ao vivo durante a reunião de apresentação com os técnicos.

## Como Alojar no GitHub Pages
1. Crie um repositório no seu GitHub (ex.: `sigma-manutencao`).
2. Carregue todos os ficheiros contidos neste `.zip` (`index.html`, `manifest.json`, `icon.svg`, `README.md`) para a raiz do repositório.
3. Aceda a **Settings > Pages**, selecione a branch `main` (pasta `/ (root)`) e clique em **Save**.
4. O link público/privado da aplicação ficará disponível em poucos segundos.
