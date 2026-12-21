# Proposta de contrato comum: XML e coleções MongoDB

Dec 21, 2026 · @João

## Convenções de nomes

O gateway passa a chamar-se **Farol** e todos os nomes do grupo saem desse tema, para não coincidirem com os do projeto base (`landing_pedidos`) nem com os de outros grupos. Esta é uma proposta para discutirem: mudar um nome agora custa pouco, depois de haver código custa muito.

| O quê | Convenção | Exemplo |
| --- | --- | --- |
| Documento de pedido | `solicitacao` | `<f:solicitacao>` |
| Documento de avaliação | `veredicto` | `<f:veredicto>` |
| Tipo de tarefa | `missao` | `<f:missao><f:testes>…` |
| Elementos e atributos XML | camelCase em português, sem acentos | `submetidaEm`, `maxTokensResposta` |
| Prefixo XML | `f` (de Farol) | `xmlns:f="…"` |
| Coleções operacionais | `op_` | `op_saldos`, `op_cache` |
| Camadas Medallion | `bronze_`, `prata_`, `ouro_` (em português) | `prata_solicitacoes` |
| Registos com erros | `quarentena_` | `quarentena_registos` |
| Camada semântica | `sem_` | `sem_catalogo` |
| Campos MongoDB | camelCase, unidade no nome quando há | `custoEUR`, `latenciaMs` |

Os valores dos CSV (`correcao`, `aceite_com_alteracoes`, `publico`, `interno`, `confidencial`) mantêm-se tal como estão, para que a carga inicial e os pedidos novos usem o mesmo domínio sem tradução.

## Vocabulário XML: namespace, versões e tipos comuns

Cada versão principal do vocabulário tem o seu namespace, e a API escolhe o XSD pelo namespace do elemento raiz. Assim a v1 e a v2 coexistem: um programador com um cliente antigo continua a enviar v1 e é validado com o XSD da v1.

- **Namespace:** `https://nortecsoft.pt/farol/v1` (a futura v2 será `…/farol/v2`).
- **Versão menor:** atributo obrigatório `versaoVocabulario` na raiz, com padrão `1\.[0-9]+` (por exemplo `1.0`, `1.1`). Mudanças compatíveis sobem a versão menor; mudanças que partem documentos antigos criam um namespace novo.
- **Ficheiros:** `xsd/v1/farol-tipos.xsd` (tipos comuns), `xsd/v1/farol-solicitacao.xsd` e `xsd/v1/farol-veredicto.xsd`, os dois últimos com `xs:include` do primeiro.
- **Extensão futura:** cada missão termina com `xs:any namespace="##other" minOccurs="0"`, para que se possam acrescentar campos de outro namespace sem partir a v1.

### Tipos comuns (`farol-tipos.xsd`)

| Tipo | Base | Restrição |
| --- | --- | --- |
| `CodigoSolicitacao` | `xs:string` | padrão `R[0-9]{6}` |
| `CodigoProgramador` | `xs:string` | padrão `U[0-9]{3}` |
| `CodigoEquipa` | `xs:string` | padrão `T[0-9]{2}` |
| `CodigoProjeto` | `xs:string` | padrão `P[0-9]{2}` |
| `CodigoModelo` | `xs:string` | padrão `M[0-9]{1,2}` |
| `VersaoVocabulario` | `xs:string` | padrão `1\.[0-9]+` |
| `Instante` | `xs:dateTime` | sem restrição extra |
| `Sensibilidade` | enumeração | `publico`, `interno`, `confidencial` |
| `TipoMissao` | enumeração | `correcao`, `refatorizacao`, `testes`, `explicacao`, `seguranca` |
| `Linguagem` | enumeração | `java`, `typescript`, `javascript`, `python`, `kotlin`, `swift`, `csharp`, `sql`, `bash`, `yaml`, `css` |
| `Desfecho` | enumeração | `aceite`, `aceite_com_alteracoes`, `rejeitado` |
| `TextoCurto` | `xs:string` | 1 a 300 caracteres |
| `TextoLongo` | `xs:string` | 1 a 2000 caracteres |
| `ContagemTestes` | `xs:nonNegativeInteger` | máximo 500 |

A lista de linguagens é exatamente a que aparece nos dados (normalizada para minúsculas).

## Documento de pedido: `solicitacao`

Uma solicitação tem cinco blocos fixos e uma `missao` com exatamente um filho, escolhido por `xs:choice` conforme o tipo de tarefa. Cada tipo de missão traz os seus campos próprios.

```xml
<f:solicitacao xmlns:f="https://nortecsoft.pt/farol/v1"
               versaoVocabulario="1.0" codigo="R024301"
               submetidaEm="2026-07-02T10:15:00">
  <f:autoria programador="U033" equipa="T06" projeto="P11"/>
  <f:missao>
    <f:correcao>
      <f:mensagemErro>NullPointerException em PagamentoService.java:88</f:mensagemErro>
      <f:comportamentoEsperado>Devolver 404 quando o token expirou</f:comportamentoEsperado>
      <f:passosReproducao>Chamar /pagamentos com token expirado</f:passosReproducao>
    </f:correcao>
  </f:missao>
  <f:contexto linguagem="java">
    <f:ficheiro caminho="src/main/java/pt/nortecsoft/PagamentoService.java">
      <f:excerto linhaInicio="80" linhaFim="95"><![CDATA[ ...código... ]]></f:excerto>
    </f:ficheiro>
  </f:contexto>
  <f:limites modelo="M2" maxTokensResposta="2000" sensibilidade="interno"/>
  <f:template versao="2"/>
  <f:resumo>Corrigir NPE no gateway de pagamentos (tokens expirados)</f:resumo>
</f:solicitacao>
```

### Campos próprios de cada missão

| Missão | Elementos | Restrições |
| --- | --- | --- |
| `correcao` | `mensagemErro`, `comportamentoEsperado`, `passosReproducao`? | os dois primeiros obrigatórios |
| `refatorizacao` | `objetivo`+, `preservarInterface` | `objetivo` em `legibilidade`, `desempenho`, `duplicacao`, `modularidade`; `preservarInterface` booleano |
| `testes` | `framework`, `nivel`, `casoACobrir`+ | `framework` em `junit`, `pytest`, `jest`, `xunit`, `xctest`, `kotest`; `nivel` em `unitario`, `integracao`; 1 a 20 casos |
| `explicacao` | `publicoAlvo`, `formato` | `publicoAlvo` em `estagiario`, `junior`, `pleno`, `senior`; `formato` em `comentarios`, `readme`, `resumo` |
| `seguranca` | `categoria`+, `referencia`? | `categoria` em `injecao`, `xss`, `autenticacao`, `controlo_acesso`, `segredos_expostos`, `criptografia`, `dependencias`; `referencia` em `owasp_top10`, `cwe_top25` |

### Restrições gerais

- `contexto` tem de 1 a 10 `ficheiro`, e cada ficheiro de 1 a 5 `excerto`; `linhaInicio` e `linhaFim` são inteiros positivos.
- `maxTokensResposta` vai de 1 a 32000 (o menor contexto dos modelos é 32 000 tokens).
- `template/@versao` é um inteiro de 1 a 9.
- `resumo` é `TextoCurto` e é o texto que serve de prompt e de chave da cache.
- O XSD 1.0 não compara valores entre si (por exemplo, `linhaFim` maior que `linhaInicio`): essas verificações ficam na API e são justificadas no relatório.

### JSON produzido pelo XSLT

O XSLT achata `autoria` e `limites` e põe a missão como `tipo` mais `detalhes`. É este o formato que a API guarda em `op_solicitacoes.conteudo`.

```json
{
  "codigo": "R024301",
  "versaoVocabulario": "1.0",
  "submetidaEm": "2026-07-02T10:15:00",
  "programador": "U033", "equipa": "T06", "projeto": "P11",
  "missao": {
    "tipo": "correcao",
    "detalhes": {
      "mensagemErro": "NullPointerException em PagamentoService.java:88",
      "comportamentoEsperado": "Devolver 404 quando o token expirou",
      "passosReproducao": "Chamar /pagamentos com token expirado"
    }
  },
  "linguagem": "java",
  "ficheiros": [ { "caminho": "src/main/java/...", "excertos": [ { "linhaInicio": 80, "linhaFim": 95, "codigo": "..." } ] } ],
  "limites": { "modelo": "M2", "maxTokensResposta": 2000, "sensibilidade": "interno" },
  "templateVersao": 2,
  "resumo": "Corrigir NPE no gateway de pagamentos (tokens expirados)"
}
```

## Documento de avaliação: `veredicto`

O veredicto reutiliza os mesmos códigos e o mesmo namespace da solicitação, e só aceita `balancoTestes` quando faz sentido.

```xml
<f:veredicto xmlns:f="https://nortecsoft.pt/farol/v1"
             versaoVocabulario="1.0" solicitacao="R024301"
             avaliadoEm="2026-07-02T11:40:00">
  <f:desfecho>aceite_com_alteracoes</f:desfecho>
  <f:balancoTestes gerados="12" passaram="10"/>
  <f:nota>Os testes de fronteira precisaram de ajuste.</f:nota>
</f:veredicto>
```

| Elemento ou atributo | Tipo comum | Obrigatório |
| --- | --- | --- |
| `@solicitacao` | `CodigoSolicitacao` | sim |
| `@avaliadoEm` | `Instante` | sim |
| `@versaoVocabulario` | `VersaoVocabulario` | sim |
| `desfecho` | `Desfecho` | sim |
| `balancoTestes/@gerados`, `@passaram` | `ContagemTestes` | só em missões `testes` |
| `nota` | `TextoLongo` | não |

O XSD não sabe de que missão era a solicitação, por isso a API confirma três regras antes de guardar: a solicitação existe e foi respondida, `balancoTestes` só aparece em missões `testes`, e `passaram` não excede `gerados`.

JSON produzido pelo XSLT:

```json
{
  "solicitacao": "R024301",
  "versaoVocabulario": "1.0",
  "avaliadoEm": "2026-07-02T11:40:00",
  "desfecho": "aceite_com_alteracoes",
  "testes": { "gerados": 12, "passaram": 10 },
  "nota": "Os testes de fronteira precisaram de ajuste."
}
```

## Coleções operacionais (`op_`)

As coleções `op_` são as únicas que a API de pedidos lê e escreve no momento de cada pedido. O enunciado proíbe que as políticas e a cache dependam das camadas Medallion, por isso ficam aqui e não em `prata_` ou `ouro_`.

| Coleção | `_id` | Campos principais | Quem escreve |
| --- | --- | --- | --- |
| `op_equipas` | `"T01"` | `nome`, `departamento`, `orcamentoMensalEUR`, `modelosAutorizados` (array) | carga inicial |
| `op_modelos` | `"M1"` | `nome`, `fornecedor`, `preco: { entradaPorMilhaoEUR, saidaPorMilhaoEUR }`, `contextoMaxTokens`, `sensibilidadeMax`, `nivelSensibilidade` (1 a 3), `latenciaMediaMs` | carga inicial |
| `op_programadores` | `"U001"` | `nome`, `email`, `equipa`, `perfil`, `dataEntrada` | carga inicial |
| `op_projetos` | `"P01"` | `nome`, `equipa`, `linguagemPrincipal`, `sensibilidade` | carga inicial |
| `op_templates` | `"TPL-testes-v2"` | `missao`, `versao`, `emVigorDesde`, `descricao` | carga inicial |
| `op_saldos` | `"T01-2026-07"` | `equipa`, `mes`, `pedidos`, `tokensEntrada`, `tokensSaida`, `custoEUR`, `orcamentoEUR`, `atualizadoEm` | pipeline de registo, em cada pedido |
| `op_cache` | impressão digital (SHA-256) | `modelo`, `missao`, `linguagem`, `templateVersao`, `resposta`, `tokensEntrada`, `tokensSaida`, `custoEUR`, `solicitacaoOrigem`, `criadaEm`, `usos`, `ultimoUsoEm`, `embedding`? | pipeline de registo |
| `op_solicitacoes` | `"R024301"` | `recebidaEm`, `xmlOriginal`, `conteudo` (JSON do XSLT), `estado`, `motivoRejeicao`, `errosValidacao`, `consumo: { tokensEntrada, tokensSaida, custoEUR, latenciaMs }`, `resposta`, `chaveCache` | `POST /solicitacoes` |
| `op_veredictos` | `"R024301"` | `recebidoEm`, `xmlOriginal`, `conteudo`, `aceite` (booleano), `motivoRecusa` | `POST /veredictos` |

- **Endpoints:** `POST /solicitacoes` e `POST /veredictos`, a devolver sempre JSON.
- **Estados e motivos:** os mesmos dos CSV (`respondido`, `cache`, `rejeitado`; `xsd_invalido`, `modelo_nao_autorizado`, `dados_confidenciais`, `orcamento_esgotado`), mais `pedido_duplicado` e `erro_modelo` para casos novos da API.
- **Chave da cache:** SHA-256 de `modelo | missao | linguagem | templateVersao | resumo` normalizado (minúsculas, espaços colapsados). O campo `embedding` só é usado se fizerem a cache semântica.
- **Política de sensibilidade:** compara `nivelSensibilidade` do modelo com o nível da solicitação (`publico`=1, `interno`=2, `confidencial`=3). Assim a regra é um `$lte` simples.
- **Pipelines:** `pipelines/politicas-farol.json`, `pipelines/cache-procurar.json` e `pipelines/registo-efeitos.json`, cada uma importada pelo endpoint que a usa.

## Camadas bronze, prata e ouro

A bronze guarda os dados como chegaram, a prata junta CSV e API num só formato limpo, e a ouro tem uma coleção pronta por grupo de perguntas. Todas as passagens usam `$merge` com `on: "_id"`, o que as torna idempotentes: correr duas vezes não duplica nada.

**Políticas e cache usam `op_`; as análises passam por bronze, prata e ouro.**

```mermaid
flowchart TD
  XML["Pedidos XML<br/>solicitacao e veredicto"] -->|"XSD, XSLT, políticas, cache"| OP["op_ (operacional)<br/>saldos, cache, solicitações"]
  CSV["CSV da carga inicial<br/>jan a jun 2026, uma só vez"] -->|importação| BR["bronze_<br/>linhas tal como chegaram"]
  OP --> PR["prata_<br/>limpo e unificado"]
  BR --> PR
  PR --> QU["quarentena_<br/>registos com erros"]
  PR --> OU["ouro_<br/>uma por pergunta"]
  OU --> API["API analítica<br/>Q1 a Q10 em JSON"]
  OU --> CH["Atlas Charts<br/>dashboard com contexto"]
  OU -.->|scripts registam| SEM["sem_<br/>proveniência, qualidade (DQV), catálogo"]
  SEM -.-> CH
```

A API de pedidos só toca nas coleções `op_`; os scripts Medallion leem `op_` e `bronze_` em lote e registam cada execução em `sem_`.

### Bronze

| Coleção | Origem | Conteúdo |
| --- | --- | --- |
| `bronze_pedidos`, `bronze_avaliacoes`, `bronze_equipas`, `bronze_modelos`, `bronze_programadores`, `bronze_projetos`, `bronze_templates` | CSV, carga inicial única | cada linha tal como está, mais `_ingestao: { ficheiro, linha, carregadoEm }` |
| `op_solicitacoes`, `op_veredictos` | API | servem de bronze dos dados novos, porque já guardam o XML original |

### Prata

`prata_solicitacoes` tem um documento por pedido, venha do CSV ou da API, com o veredicto embebido (relação 1 para 1, lida sempre em conjunto).

```json
{
  "_id": "R004793",
  "origem": "csv",
  "instante": ISODate("2026-02-09T11:20:58Z"),
  "tempo": { "dia": "2026-02-09", "mes": "2026-02", "semanaIso": "2026-W07", "hora": 11, "diaSemana": 1 },
  "programador": { "id": "U033", "perfil": "pleno" },
  "equipa": { "id": "T06", "nome": "DevOps e Segurança" },
  "projeto": { "id": "P11", "nome": "…" },
  "missao": "refatorizacao",
  "linguagem": "sql",
  "modelo": { "id": "M1", "nome": "nc-mini" },
  "templateVersao": 1,
  "estado": "respondido",
  "motivoRejeicao": null,
  "consumo": { "tokensEntrada": 1718, "tokensSaida": 2149, "custoEUR": 0.00155, "latenciaMs": 489 },
  "veredicto": { "desfecho": "aceite", "avaliadoEm": ISODate("…"), "testes": null },
  "resumo": "…"
}
```

- **Padrões de modelação:** referência estendida (copia `nome` e `perfil` para não precisar de `$lookup` nas consultas), padrão calculado (`custoEUR` e `tempo` calculados uma vez) e documento embebido para o veredicto.
- **Limpeza:** tipos convertidos (`$toInt`, `$toDate`), linguagens em minúsculas (`Java` para `java`), missões normalizadas (`Correção` para `correcao`, `refactor` para `refatorizacao`, `Testes` para `testes`).
- **Quarentena:** o que não se pode corrigir vai para `quarentena_registos` com `{ colecaoOrigem, registo, problemas: [...], detetadoEm }`. Nos dados há, por exemplo, 25 `pedidoId` repetidos.

### Ouro

| Coleção | Grão (`_id`) | Medidas | Perguntas |
| --- | --- | --- | --- |
| `ouro_saldo_equipa_mes` | equipa, mês | `tokens`, `custoEUR`, `orcamentoEUR`, `percentagemOrcamento`, `acima80` | Q1 |
| `ouro_procura_diaria` | dia, missão, linguagem, projeto | `pedidos` | Q2 |
| `ouro_desempenho_modelo` | modelo, missão, linguagem, mês | `avaliados`, `aceites`, `aceitesComAlteracoes`, `custoEUR`, `testesGerados`, `testesPassaram` | Q3, Q4, Q8 |
| `ouro_consumo_programador_dia` | programador, dia | `tokens`, `custoEUR`, `equipa`, `perfil` | Q5 |
| `ouro_rejeicoes_semana` | motivo, equipa, semana ISO | `pedidos`, `tokensEvitadosEstimados`, `custoEvitadoEUR` | Q6 |
| `ouro_procura_horaria` | dia, hora | `pedidos`, `somaLatenciaMs`, `respondidos` | Q7 |
| `ouro_cache_mes` | mês | `pedidos`, `daCache`, `tokensPoupados`, `custoPoupadoEUR` | Q9 |
| `ouro_templates_missao` | missão, versão do template | `pedidos`, `somaTokens`, `avaliados`, `aceitesTotal` | Q10 |

As medidas são somas e contagens, não médias nem percentagens prontas, para que a API possa juntar períodos (por exemplo, vários dias) e só depois dividir. A estimativa de Q6 usa a média de tokens dos pedidos respondidos com o mesmo modelo e a mesma missão.

Scripts: `medallion/01-bronze.js`, `medallion/02-prata.js`, `medallion/03-ouro.js`, corridos em lote (por exemplo, no fim do dia), o que se justifica porque as políticas usam `op_` e não precisam da prata atualizada ao segundo.

## Camada semântica (`sem_`)

Três coleções descrevem as outras, e são preenchidas pelos próprios scripts Medallion no fim de cada execução, nunca à mão.

| Coleção | Vocabulário | Um documento por | Campos principais |
| --- | --- | --- | --- |
| `sem_proveniencia` | PROV-O | execução de um script | `_id: "exec-2026-07-02T23:00-prata"`, `tipo: "prov:Activity"`, `script`, `usou: ["bronze_pedidos", "op_solicitacoes"]`, `gerou: ["prata_solicitacoes"]`, `agente`, `iniciadaEm`, `terminadaEm`, `registosLidos`, `registosEscritos` |
| `sem_qualidade` | DQV | métrica por coleção e execução | `alvo`, `metrica` (por exemplo `completude.consumo.latenciaMs`), `dimensao` (`dqv:completeness`, `dqv:consistency`), `valor`, `unidade`, `calculadaEm`, `execucao` (liga a `sem_proveniencia`) |
| `sem_catalogo` | inspirado em DCAT | coleção | `_id` (nome da coleção), `titulo`, `descricao`, `camada`, `grao`, `perguntas: ["Q1"]`, `campos: [{ nome, tipo, unidade, descricao }]`, `ultimaExecucao` |

- **Métricas DQV mínimas:** completude de cada campo de `prata_solicitacoes`, percentagem de rejeitados por motivo, percentagem de registos em `quarentena_registos` por coleção de origem.
- **Para o LLM e para a dashboard:** `sem_catalogo` é o contexto do assistente opcional, e o Atlas Charts lê `sem_catalogo`, `sem_proveniencia` e `sem_qualidade` para mostrar a descrição, a última atualização e a qualidade de cada indicador.
- **Scripts:** `semantica/proveniencia.js` (função partilhada que cada script Medallion chama), `semantica/qualidade.js`, `semantica/catalogo.js`.

## O que decidir juntos antes de dividir

Estas cinco decisões afetam o trabalho dos três; o resto pode ser decidido por quem faz cada parte.

- [ ] Aceitar ou mudar o tema e os prefixos (`Farol`, `op_`, `bronze_`, `prata_`, `ouro_`, `quarentena_`, `sem_`).
- [ ] Fechar a lista de elementos da `solicitacao` e do `veredicto`, sobretudo os campos de cada missão.
- [ ] Confirmar o formato JSON que sai do XSLT, porque é o que a API guarda e o que a prata lê.
- [ ] Confirmar o documento de `prata_solicitacoes`, porque todas as consultas Q1 a Q10 partem dele.
- [ ] Decidir se fazem a cache semântica (campo `embedding` e Atlas Vector Search) ou só a exata.
