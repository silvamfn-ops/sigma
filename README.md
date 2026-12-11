# SIGMA — Gestão e Manutenção de Instalações (v1.2)

Aplicação web progressiva (PWA) para gestão de ocorrências, ordens de trabalho, plantas de piso e equipas técnicas (Comando-Geral / CCS).

## Novidades nesta versão (v1.2)
- **Edição de Militares / Técnicos:** Possibilidade de editar posto, nome, função/secção e perfil de acesso diretamente nos cartões de *Equipas & Pessoal Técnico*.
- **Eliminação com Controlo de Dependências:** Ao tentar eliminar um militar/técnico, o sistema verifica automaticamente se existem tarefas/ocorrências ativas (não concluídas) alocadas ao mesmo:
  - Exibe um **aviso crítico** com a lista das tarefas em curso.
  - Permite **reatribuir** todas as tarefas pendentes a outro técnico ativo antes da eliminação.
  - Permite **eliminar e deixar por atribuir** (passando as tarefas para estado pendente sem técnico alocado).
- **Controlo de Permissões por Perfil:** As opções de criar, editar e eliminar técnicos estão disponíveis para os perfis de **Supervisor** e **Logística**.

## Instalação / Deploy (GitHub Pages)
1. Extrair o conteúdo deste ficheiro ZIP para a pasta do repositório local (`sigma`).
2. Substituir os ficheiros existentes (`index.html`, `manifest.json`, `icon.svg`, `README.md`).
3. Efetuar *commit* e *push* para o branch principal (`main` ou `gh-pages`).
