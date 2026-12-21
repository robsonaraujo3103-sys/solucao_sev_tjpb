# SEV-Relatoria

A **Solução Eletrônica de Votos (SEV-Relatoria)** é um painel web do Tribunal de Justiça da Paraíba para apoiar o trabalho do(a) Relator(a) **antes, durante e depois da sessão de julgamento**.

O sistema permite importar minutas, organizar a pauta, registrar resultados, revisar o texto do voto e gerar ata e arquivos de backup, tudo no navegador.

## Acesso

Painel publicado no GitHub Pages:

**https://robsonaraujo3103-sys.github.io/solucao_sev_tjpb/**

Também é possível abrir o arquivo `index.html` localmente no navegador.

## Principais funcionalidades

- Importação de um voto ou de vários votos em lote (`.pdf`, `.docx`, `.doc`, `.docm`, `.dot`, `.dotx`, `.odt`, `.txt`, `.html`).
- Extração automática de metadados a partir do arquivo, como número CNJ, classe, partes e assessor.
- Organização da pauta por órgão julgador, relator(a), data da sessão, modalidade e número inicial da ordem.
- Busca e filtros da pauta (Todos, Pendentes, Julgados e Prioridades).
- Registro de resultado, adiamento, prioridade e sustentação oral.
- Leitura e edição do voto, com modo de correção em vermelho, citação longa e exportação para `.docx`, `.odt`, `.doc` ou PDF A4.
- Geração de ata de julgamento.
- Atalhos para sistemas institucionais, Google Workspace e ferramentas de pesquisa.
- Tema claro/escuro, assistente de IA e motor de aprendizado adaptativo.

## Como usar

1. Abra o painel pelo link do GitHub Pages.
2. Selecione o órgão julgador, o(a) relator(a), a data da sessão e o número inicial da pauta.
3. Importe um voto avulso ou um lote de minutas.
4. Na lista da pauta, abra o processo, revise o texto e registre o resultado.
5. Ao final, gere a ata e exporte um backup da sessão em `.pir`.

Para facilitar a importação, as minutas devem estar em `.odt` ou `.docx`, com nomenclatura que inclua a sigla do recurso, o CNJ, a sigla do assessor e um resumo.

## Dados, backup e restauração

Os dados da sessão ficam salvos no **`localStorage` do navegador**, no próprio computador. Não há servidor de banco de dados neste repositório.

Chaves usadas pelo painel:

- `appState_TJPB_SEV_2026`: pauta, processos, votos e configuração da sessão.
- `tjpb_sev_theme`: tema claro ou escuro.
- `tjpb_sev_adaptive_profile`: perfil do aprendizado adaptativo.
- configuração opcional do assistente de IA, se o usuário a informar no próprio navegador.

Para **backup**, use o menu da sessão e escolha **Exportar Sessão (.pir)**. O arquivo gerado contém o estado da sessão em JSON.

Para **restaurar**, use **Carregar Sessão (.pir)** e selecione o arquivo `.pir` (ou `.json`) exportado anteriormente.

Limpar os dados do navegador apaga a pauta salva. Por isso, exporte o `.pir` antes de trocar de computador ou de limpar o armazenamento local.

## Estrutura de arquivos

```text
.
├── index.html                                 # Painel da SEV-Relatoria (página inicial)
├── README.md                                  # Documentação do projeto
└── solu_o_eletr_nica_de_votos_tjpb (13).html  # Cópia original enviada ao repositório
```

O GitHub Pages publica o conteúdo da branch `main`. Depois que as alterações forem mescladas na `main`, o painel em https://robsonaraujo3103-sys.github.io/solucao_sev_tjpb/ é atualizado.

Para atualizar o sistema:

1. Altere `index.html` em uma branch.
2. Abra um Pull Request para a `main`.
3. Após o merge, aguarde a publicação automática do GitHub Pages.
