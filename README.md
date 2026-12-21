# Soluções de Prompts – Juizados Especiais (JEC e JECRIM) – TJPB

Acervo de prompts jurídicos para os Juizados Especiais Cíveis (JEC) e Criminais (JECRIM) do Tribunal de Justiça da Paraíba. A página reúne modelos prontos para despachos, decisões e sentenças, com ferramentas para copiar, editar e montar o comando da minuta.

## Site publicado

https://solucoessustentaveistjpb-alt.github.io/Prompts_Juizados/

## Principais funcionalidades

A aplicação é uma página estática (`index.html`) com três módulos:

1. **Acervo JEC & JECRIM** — catálogo com 143 modelos, identificados pelos números 1 a 44 e 89 a 187. Os modelos estão agrupados em:
   - Parte I: Ritos Iniciais JEC
   - Parte II: Turma & JECRIM
   - Parte III: Integração CPC
   - Parte IV: Consumo & CDC
   - Parte V: Cálculos & Tutelas
   - Parte VI: Casos Práticos
2. **Edição de Prompt** — estúdio para abrir um modelo, criar um texto do zero, inserir variáveis de anonimização e copiar o resultado.
3. **Gabinete IA & Minuta** — área para montar o comando da minuta, importar o texto dos autos e, quando o serviço estiver disponível, solicitar a geração.

Outros recursos da página:

- busca por texto (atalho `Ctrl+K` ou `Cmd+K`);
- filtros por tipo de ato (despacho, decisão ou sentença), por parte do acervo e por taxonomia dos casos práticos;
- cópia do prompt com o comando-mestre e as instruções finais do JEC;
- consulta resumida à Resolução CNJ nº 615/2025;
- importação local de arquivos PDF, DOCX ou TXT, com extração do texto no próprio navegador;
- cópia do prompt e abertura do Minuta IA TJPB;
- download da minuta gerada em arquivo `.txt`;
- tema claro ou escuro e identificação pelo primeiro nome na abertura da página.

## Como usar

1. Abra o site publicado e informe o primeiro nome na tela inicial.
2. No acervo, pesquise ou filtre o modelo desejado.
3. Use **Copiar** para levar o prompt à área de transferência, **Editar** para ajustar o texto no estúdio ou **Minutar** para enviá-lo ao Gabinete IA.
4. Se quiser partir dos autos, use **Importar Autos JEC**, selecione um PDF, DOCX ou TXT e envie o texto extraído ao estúdio ou ao Gabinete.
5. No Gabinete, revise o comando. O botão **Minutar com Gemini JEC** envia o texto para `/api/gemini`. Esta publicação no GitHub Pages contém apenas arquivos estáticos e não inclui essa rota; nesse caso, copie o prompt e utilize-o em outra ferramenta, como o Minuta IA TJPB.
6. Depois de revisar a minuta, copie o texto ou baixe o arquivo `.txt`.

A revisão humana da minuta permanece necessária. Não cole no prompt dados pessoais ou sigilosos sem a anonimização adequada.

## Dados salvos, importação e exportação

Não há servidor de dados neste repositório. O navegador usa `localStorage` para guardar, nesta máquina:

| Chave | Conteúdo |
| --- | --- |
| `tjpb_theme` | tema claro ou escuro |
| `tjpb_nome_servidor` | primeiro nome informado na abertura |
| `tjpb_gemini_profile` | perfil selecionado do serviço Gemini |
| `tjpb_jec_prompt_custom` | título e texto do rascunho salvo no estúdio |

O rascunho é gravado no `localStorage`, mas a página não o recarrega automaticamente ao ser aberta de novo. Não há `IndexedDB` nem função de backup ou restauração desses dados locais.

A importação existente lê PDF, DOCX ou TXT dos autos no navegador. A exportação existente copia o prompt e baixa a minuta gerada em `.txt`. Limpar os dados do site no navegador apaga o que estiver salvo localmente.

## Estrutura principal

```text
Prompts_Juizados/
├── index.html                 # página única: interface, estilos e acervo de prompts
├── README.md                  # este arquivo
├── .nojekyll                  # publicação estática no GitHub Pages
└── .github/workflows/static.yml  # publicação automática no GitHub Pages
```

A página carrega, por CDN, Tailwind CSS, Font Awesome, PDF.js e Mammoth.js.

## Como atualizar

1. Altere os arquivos necessários em um branch.
2. Abra um Pull Request para a `main`.
3. Depois da mesclagem na `main`, o workflow `Deploy static content to Pages` publica o conteúdo no GitHub Pages.

O site em https://solucoessustentaveistjpb-alt.github.io/Prompts_Juizados/ passa a refletir a versão mesclada após a conclusão dessa publicação.
