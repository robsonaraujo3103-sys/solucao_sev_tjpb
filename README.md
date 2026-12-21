# Solução Eletrônica de Votos (SEV-Relatoria) — TJPB

Aplicação web para apoiar o trabalho do(a) Relator(a) antes, durante e depois da sessão de julgamento. A ferramenta organiza a pauta, permite revisar e corrigir minutas de voto e registra o andamento da sessão no próprio navegador.

## Site publicado

- Página do repositório no GitHub Pages: [https://robsonaraujo3103-sys.github.io/solucao_sev_tjpb/](https://robsonaraujo3103-sys.github.io/solucao_sev_tjpb/)
- Aplicação: [abrir o arquivo HTML no GitHub Pages](https://robsonaraujo3103-sys.github.io/solucao_sev_tjpb/solu_o_eletr_nica_de_votos_tjpb%20(13).html)

A aplicação é um único arquivo HTML e funciona no navegador, sem instalação. Também pode ser aberta localmente a partir desse arquivo.

## Principais funcionalidades

- Importação de um voto ou de vários arquivos em lote (`.pdf`, `.docx`, `.doc`, `.docm`, `.dot`, `.dotx`, `.odt`, `.txt`, `.html`)
- Extração automática de dados do arquivo, como número no padrão CNJ, classe, partes e assessor(a), quando esses dados aparecem no nome ou no texto
- Pauta com busca, filtros (Todos, Pendentes, Julgados e Prioridades) e ordenação por gabinete ou por sessão
- Marcação de prioridade legal, sustentação oral, adiamento e resultado do julgamento
- Editor do voto com formatação, citação longa, modo de correção em vermelho e restauração do texto original
- Exportação do voto corrigido em `.docx`, `.odt`, `.doc` ou impressão em PDF A4
- Geração de ata da sessão para cópia
- Atalhos para sistemas institucionais, pesquisa e ferramentas de trabalho
- Tema claro/escuro, motor de atalhos adaptativos e painel de assistente de IA
- Backup e restauração da sessão em arquivo `.pir`

## Como usar

1. Abra a aplicação no navegador.
2. Selecione o órgão julgador, o(a) relator(a), a data, a modalidade e o número inicial da pauta.
3. Use **Importar Voto** ou **Importar Lote** para carregar as minutas.
4. Na lista da pauta, abra o processo, revise o texto e clique em **Salvar Voto** quando terminar a edição.
5. Registre o resultado (por exemplo, provido, improvido ou adiado) e acompanhe os contadores da sessão.
6. Exporte o voto corrigido, gere a ata ou salve um backup da sessão no menu de ações.

## Dados, backup e importação

Os dados ficam salvos no `localStorage` do navegador, neste computador e neste perfil.

São gravados localmente:

- a pauta e o conteúdo dos votos da sessão;
- o tema claro ou escuro;
- o perfil de atalhos adaptativos;
- a chave usada pelo assistente de IA, quando informada no navegador.

Para backup, use **Exportar Sessão (.pir)** no menu de ações. Para restaurar, use **Carregar Sessão (.pir)** e selecione um arquivo `.pir` ou `.json`. O perfil adaptativo também pode ser exportado em JSON.

**Limpar Pauta Atual** apaga os processos da pauta gravados no navegador. Exporte a sessão antes, se precisar conservar o trabalho.

Os arquivos importados são lidos no navegador. Evite carregar documentos com dados sigilosos em computador compartilhado e guarde o backup `.pir` em local seguro.

## Estrutura de arquivos

```text
README.md
solu_o_eletr_nica_de_votos_tjpb (13).html
```

- `README.md`: documentação do projeto.
- `solu_o_eletr_nica_de_votos_tjpb (13).html`: aplicação completa (interface, estilos e lógica).

## Como atualizar

1. Altere o arquivo da aplicação ou esta documentação.
2. Envie a alteração e mescle na branch `main`.
3. Alterações mescladas na `main` atualizam o GitHub Pages.

O site já é servido pelo GitHub Pages deste repositório.
