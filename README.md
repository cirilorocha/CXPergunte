# CXPergunte - Função Personalizada para Parâmetros

## 📋 Descrição

A função **CXPergunte** é uma versão aprimorada da função padrão `Pergunte()` do Protheus/TOTVS, oferecendo maior flexibilidade na criação de telas de parâmetros. Permite definir perguntas dinamicamente através de arrays, sem necessidade de criar registros no SX1.

- **Autor:** Cirilo Rocha
- **Versão documentada:** 1.45 (14/12/2026)
- **Repositório:** https://github.com/cirilorocha/CXPergunte

Exemplo1:

<img width="683" height="708" alt="image" src="https://github.com/user-attachments/assets/8051cff4-8bd3-4d26-8cab-b232857f9550" />



Exemplo2:

<img width="686" height="262" alt="image" src="https://github.com/user-attachments/assets/6bf6eaf2-aefc-4cc4-8fd8-2a1a09c91b3f" />


## 🚀 Principais Características

- ✅ **Compatibilidade Total**: Usa exatamente os mesmos parâmetros da função `Pergunte()` padrão
- ✅ **Perguntas Dinâmicas**: Define perguntas via array, sem depender do SX1
- ✅ **Multilíngue**: Suporte para Português, Espanhol e Inglês (perguntas e opções de combo)
- ✅ **Seleção de Arquivos Flexível**: Permite máscaras, diretório inicial e configurações avançadas
- ✅ **Help Personalizado**: Suporte a help customizado ou padrão do sistema, com painel de help na própria tela
- ✅ **Vinculação de Variáveis**: Liga automaticamente MV_PAR## com variáveis personalizadas
- ✅ **Validações Customizadas**: Suporte a validações por código ou CodeBlock
- ✅ **Tipos Especiais**: Range, Combo, File, Texto Simples e campos tradicionais
- ✅ **Texto Simples (`S`)**: Campo somente leitura, para exibir informações na tela de parâmetros
- ✅ **Seleção Multi-Opções (F3)**: Tela de múltipla seleção a partir de campos combo do dicionário (`F3 = COMBO`) ou de opções informadas manualmente (`F3 = S=SIM;N=NÃO`)
- ✅ **F3 Customizado**: Consulta padrão (SXB) ou CodeBlock próprio
- ✅ **Identificação das Variáveis**: Tooltip e help exibem o nome das variáveis vinculadas à pergunta
- ✅ **Perfil de Usuário**: Salva e recupera as respostas por usuário/grupo de perguntas (opcional)
- ✅ **Grupo Opcional sem Perfil**: O grupo de perguntas só é obrigatório quando o perfil de usuário é utilizado
- ✅ **Picture Automática**: Máscara numérica gerada a partir do tamanho/decimais, ou picture personalizada
- ✅ **Funções Auxiliares**: `U_CXMakeExp` (Range → SQL/AdvPL) e `U_CXSetMVValue` (altera parâmetro/perfil sem abrir a tela)

## 📝 Sintaxe

```advpl
User Function CXPergunte(
                        , ucPergunta     ; //-- Grupo de perguntas (obrigatório apenas se lUseProf = .T. ou ao carregar do SX1)
                        , ulAsk          ; //-- Exibir tela (.T./.F.)
                        , ucTitle        ; //-- Título da tela
                        , lOnlyView      ; //-- Legado - não usado
                        , oDlg           ; //-- Legado - não usado
                        , lUseProf       ; //-- Usar perfil de usuário (.T.)
                        , aPergs         ; //-- Array com definição das perguntas
                        , lBreakLine     ; //-- Quebra linha no título (.F.)
                        , lHasHelp       ; //-- Mostrar botão Help (.T.)
                        , lValFilGC      ; //-- Legado - não usado
                        ) AS Logical
```

### Parâmetros

| # | Parâmetro | Padrão | Descrição |
|---|-----------|--------|-----------|
| 01 | `ucPergunta` | `NIL` | Grupo de perguntas. Se omitido, é obtido de `aPergs[1][1]`. Só é obrigatório se `lUseProf = .T.` (usado como chave do perfil) ou quando as perguntas são carregadas do SX1 |
| 02 | `ulAsk` | `.T.` | `.T.` exibe a tela; `.F.` apenas carrega/ajusta os parâmetros (sem tela) |
| 03 | `ucTitle` | `'Parâmetros'` | Título da janela |
| 04 | `lOnlyView` | `.F.` | Legado, sem uso (compatibilidade com `Pergunte()`) |
| 05 | `oDlg` | `NIL` | Legado, sem uso |
| 06 | `lUseProf` | `.T.` | Usa o perfil do usuário para carregar/salvar as respostas |
| 07 | `aPergs` | `NIL` | Array com as perguntas. Se não informado, carrega do SX1 |
| 08 | `lBreakLine` | `.F.` | Quebra a linha entre o texto da pergunta e o campo |
| 09 | `lHasHelp` | `.T.` | Mostra o painel de help (desligado automaticamente se nenhuma pergunta possuir help) |
| 10 | `lValFilGC` | `.F.` | Legado, sem uso |

### Retorno

- `.T.` - usuário confirmou a tela (botão **OK**)
- `.F.` - usuário cancelou (**Cancelar** / **ESC**) **ou** a função foi chamada com `ulAsk = .F.` (apenas carga dos parâmetros)

> 💡 Se o usuário cancelar, todos os `MV_PAR##` e variáveis vinculadas são restaurados para os valores que tinham antes da chamada.

## 🔧 Estrutura do Array de Perguntas

O array `aPergs` segue a mesma estrutura do SX1, com 42 posições (o array precisa ter pelo menos 11 posições; as demais são opcionais):

```advpl
// 01 /02 /03     /04     /05     /06      /07  /08     /09     /10    /11 /12   /13   /14   /15   /16   /17   /18   /19   /20   /21   /22   /23   /24   /25   /26   /27   /28   /29   /30   /31   /32   /33   /34   /35   /36   /37   /38/39  /40 /41 /42
// Grp/Ord/Desc.Pt/Desc.Es/Desc.En/Variavel/Tipo/Tamanho/Decimal/Presel/GSC/Valid/Var01/Def1P/Def1E/Def1I/Cnt01/Var02/Def2P/Def2E/Def2I/Cnt02/Var03/Def3P/Def3E/Def3I/Cnt03/Var04/Def4P/Def4E/Def4I/Cnt04/Var05/Def5P/Def5E/Def5I/Cnt05/F3/Pyme/SXG/Hlp/Pict
```

> A ordem das perguntas na tela é sempre a **ordem natural do array**; a posição [02] (Ordem) é ignorada.

### Campos utilizados pela CXPergunte

| Pos. | Campo SX1 | Uso na CXPergunte |
|------|-----------|-------------------|
| **[01]** | X1_GRUPO | Grupo de perguntas (opcional, se omitido usa o 1º parâmetro da função) |
| **[02]** | X1_ORDEM | Ignorado (vale a ordem do array) |
| **[03]** | X1_PERGUNT | Descrição da pergunta (Português) |
| **[04]** / **[05]** | X1_PERSPA / X1_PERENG | Descrição em Espanhol / Inglês (se vazio usa o Português) |
| **[06]** | X1_VARIAVL | Não utilizado (mantido por compatibilidade) |
| **[07]** | X1_TIPO | Tipo do dado: `C`, `N`, `D` |
| **[08]** | X1_TAMANHO | Tamanho |
| **[09]** | X1_DECIMAL | Decimais (numérico) |
| **[10]** | X1_PRESEL | Opção pré-selecionada do Combo (padrão 1) |
| **[11]** | X1_GSC | Tipo de componente: `G`=Get, `C`=Combo, `R`=Range, `F`=File, `S`=Texto simples |
| **[12]** | X1_VALID | Validação (string ou CodeBlock) |
| **[13]** | X1_VAR01 | **Nome da variável a vincular** ao `MV_PAR##` (veja [Variáveis Vinculadas](#-variáveis-vinculadas)) |
| **[14]** | X1_DEF01 | Combo: 1ª opção (PT) / File: opções do `cGetFile` (`GETF_*`) |
| **[15]** / **[16]** | X1_DEFSPA1 / X1_DEFENG1 | Combo: 1ª opção (ES / EN) |
| **[17]** | X1_CNT01 | Valor inicial (tipos `C`, `N`, `D`) / Range: **nome do campo** para o `U_CXMakeExp` / F3 `COMBO`: **campo do dicionário** com as opções |
| **[18]** | X1_VAR02 | Variável a vincular (usada se [13] estiver vazio, veja [Variáveis Vinculadas](#-variáveis-vinculadas)) |
| **[19]** | X1_DEF02 | Combo: 2ª opção (PT) / File: máscara (ex.: `*.csv`) |
| **[22]** | X1_CNT02 | Range: valor inicial |
| **[24]** | X1_DEF03 | Combo: 3ª opção (PT) / File: diretório inicial |
| **[29]** | X1_DEF04 | Combo: 4ª opção (PT) / File: `lAbrir` (padrão `.T.`) |
| **[34]** | X1_DEF05 | Combo: 5ª opção (PT) / File: `lServer` (padrão `.F.`) |
| **[38]** | X1_F3 | Consulta padrão, `COMBO`, lista de opções (`S=SIM;N=NÃO`) ou CodeBlock |
| **[40]** | X1_GRPSXG | Grupo de campos (SXG) para ajuste do tamanho |
| **[41]** | X1_HELP | Help (array, texto ou código de help do sistema) |
| **[42]** | X1_PICTURE | Picture do campo |

> As opções do Combo em Espanhol e Inglês ficam em [15,20,25,30,35] e [16,21,26,31,36]. Opções vazias são descartadas e, se o idioma não for informado, é usado o Português.

## 🎯 Tipos de Campo Suportados

### Componentes ([11] - X1_GSC)
- **'G'** - Campo geral/Get (padrão)
- **'C'** - Combo/múltipla escolha (até 5 opções)
- **'R'** - Range (intervalos e listas)
- **'F'** - Seleção de arquivo/diretório
- **'S'** - Texto simples: campo **somente leitura** (não permite edição) e **não é gravado no perfil do usuário**

### Tipos de Dados ([07] - X1_TIPO)
- **'C'** - Caractere
- **'N'** - Numérico
- **'D'** - Data
- **'L'** - Lógico

## 💡 Exemplos de Uso

### 1. Exemplo Básico

```advpl
User Function TestePergunte()
	
	//-- Declaração de Variáveis ----------------------------------------------
    Local aPergs := {}
    Local cPerg  := "TESTE01"
    
    //-- Pergunta simples de data
    aAdd(aPergs, {,,"Data de ?",,,,"D",08,0,,"G"})
    aAdd(aPergs, {,,"Data até ?",,,,"D",08,0,,"G"})
    
    If U_CXPergunte(cPerg,.T.,"Parâmetros de Data",,,,aPergs)
        ConOut("Data De: " + DtoC(MV_PAR01))
        ConOut("Data Até: " + DtoC(MV_PAR02))
    EndIf

Return
```

### 2. Exemplo com Range de Filiais

```advpl
User Function TesteRange()
	
	//-- Declaração de Variáveis ----------------------------------------------
    Local aPergs := {}
    
    //-- Range de filiais com validação
    aAdd(aPergs, {,,"Filiais ?",,,,"C",90,0,,"R","NaoVazio()",,"",,,"RA_FILIAL",,"",,,"",,"",,,,,"",,,,,"",,,,"XM0",,,".RHFILIAL."})
    
    If U_CXPergunte("RANGE01", .T., "Seleção de Filiais", ,,, aPergs)
        ConOut("Filiais selecionadas: " + MV_PAR01)
    EndIf

Return
```

### 3. Exemplo com Combo (Múltipla Escolha)

```advpl
User Function TesteCombo()
	
	//-- Declaração de Variáveis ----------------------------------------------
    Local aPergs := {}
    
    //-- Combo com opções predefinidas (Presel = 3, abre com "Ambos")
    aAdd(aPergs, {,,"Tipo Relatório ?",,,,"N",01,0,3,"C",,,"Sintético",,,,,"Analítico",,,,,"Ambos"})
    
    If U_CXPergunte("COMBO01", .T., "Tipo de Relatório", ,,, aPergs)
        ConOut("Opção selecionada: " + cValToChar(MV_PAR01))   //-- Número da opção (1, 2 ou 3)
    EndIf

Return
```

### 4. Exemplo com Seleção de Arquivo

```advpl
User Function TesteArquivo()
	
	//-- Declaração de Variáveis ----------------------------------------------
    Local aPergs := {}
    
    //-- Seleção de arquivo CSV
    //-- [14] opções GETF_*  [19] máscara  [24] diretório inicial  [29] lAbrir  [34] lServer
    aAdd(aPergs, {,,"Arquivo",,,,"C",100,0,,"F","U_ValidaArq()",,GETF_LOCALHARD,,,,,"*.csv",,,,,"C:\\Temp\\",,,,,.T.,,,,,.F.})
    
    If U_CXPergunte("ARQUIVO01", .T., "Selecionar Arquivo", ,,, aPergs)
        ConOut("Arquivo selecionado: " + MV_PAR01)
    EndIf

Return
```

### 5. Exemplo com Variáveis Personalizadas

```advpl
User Function TesteVariaveis()
	
	//-- Declaração de Variáveis ----------------------------------------------
    Local aPergs := {}
    
	Private dDataDe   := CtoD("01/01/25")  //-- Vinculada ao MV_PAR01
    Private dDataAte  := Date()            //-- Vinculada ao MV_PAR02
    
    //-- O nome da variável é informado na posição [13] (X1_VAR01)
    aAdd(aPergs, {,,"Data de ?",,,,"D",08,0,,"G",,"dDataDe"})
    aAdd(aPergs, {,,"Data até ?",,,,"D",08,0,,"G",,"dDataAte"})
    
    If U_CXPergunte("VAR01", .T., "Datas com Variáveis", ,,, aPergs)
        ConOut("dDataDe: " + DtoC(dDataDe))    //-- Automaticamente atualizada
        ConOut("dDataAte: " + DtoC(dDataAte))  //-- Automaticamente atualizada
    EndIf

Return
```

### 6. Exemplo com Texto Simples (tipo `S`)

O tipo `S` exibe um campo **somente leitura**, útil para colocar avisos ou informações entre os parâmetros. O campo não pode ser editado pelo usuário e **não é gravado** nem carregado do perfil.

```advpl
User Function TesteTextoSimples()
	
	//-- Declaração de Variáveis ----------------------------------------------
    Local aPergs := {}
    
    //-- [11] = "S" (texto simples), o texto exibido vem do conteúdo inicial [17]
    aAdd(aPergs, {,,"Atenção",,,,"C",60,0,,"S",,,,,,"Informe os filtros abaixo"})
    aAdd(aPergs, {,,"Data de ?",,,,"D",08,0,,"G"})
    
    If U_CXPergunte("TEXTO01", .T., "Texto Simples", ,,, aPergs)
        ConOut("Data De: " + DtoC(MV_PAR02))   //-- MV_PAR01 é o texto simples
    EndIf

Return
```

### 7. Exemplo com Seleção Multi-Opções a partir de Campo Combo (`F3 = COMBO`)

Quando o conteúdo de [38] (F3) é a palavra **`COMBO`**, ao acionar a consulta (F3 / botão da lupa) é exibida uma tela de **seleção múltipla** com as opções do campo combo (`X3_CBOX`) do dicionário de dados. O campo do dicionário é informado em **[17] (X1_CNT01)**.

O resultado é gravado no parâmetro como uma lista separada por ponto e vírgula (ex.: `F;L;R`).

```advpl
User Function TesteF3Combo()
	
	//-- Declaração de Variáveis ----------------------------------------------
    Local aPergs := {}
    Local cPerg  := "F3COMBO01"
    
    //-- Tipo Range ("R"): [17] = campo do dicionário (X3_CBOX) e também o campo usado na expressão SQL
    //-- [38] = "COMBO"
    aAdd(aPergs, {,,"Tipo de Cliente ?",,,,"C",20,0,,"R",,,,,,"A1_TIPO",,,,,,,,,,,,,,,,,,,,,"COMBO"})
    
    If U_CXPergunte(cPerg, .T., "Tipos de Cliente", ,,, aPergs)
        U_CXMakeExp(aPergs, .T.)    //-- MV_PAR01 -> A1_TIPO IN ('F','L',...)
        cQuery := "SELECT * FROM " + RetSqlName("SA1") + " SA1 WHERE " + MV_PAR01
    EndIf

Return
```

> ⚠️ Dimensione o tamanho do parâmetro ([08]) para comportar todas as opções selecionadas **mais os separadores `;`**.
> 
> ⚠️ Com o tipo `G`, o conteúdo de [17] também é usado como valor inicial do campo. Por isso, para `F3 = COMBO` prefira o tipo `R` (onde [17] é o nome do campo e o valor inicial fica em [22]).

### 8. Exemplo com Seleção Multi-Opções Informadas Manualmente (`F3 = S=SIM;N=NÃO`)

Quando [38] (F3) contém opções no formato **`CHAVE=Descrição;CHAVE=Descrição`**, a tela de múltipla seleção é montada com essas opções, sem depender do dicionário de dados.

```advpl
User Function TesteF3Opcoes()
	
	//-- Declaração de Variáveis ----------------------------------------------
    Local aPergs := {}
    Local cPerg  := "F3OPC01"
    
    //-- Opções manuais no formato CHAVE=Descrição;CHAVE=Descrição
    aAdd(aPergs, {,,"Ativo ?",,,,"C",03,0,,"G",,,,,,,,,,,,,,,,,,,,,,,,,,,"S=SIM;N=NÃO"})
    
    If U_CXPergunte(cPerg, .T., "Seleção de Opções", ,,, aPergs)
        ConOut("Ativo: " + MV_PAR01)                    //-- Ex.: "S;N"
        cIn := FormatIn(MV_PAR01, ";")                  //-- ('S','N')  -> uso em cláusula IN
    EndIf

Return
```

> ⚠️ Todas as chaves devem ter o **mesmo tamanho** (ex.: `S`, `N`, `A`, `F`...). O título da tela de seleção é a própria descrição da pergunta (sem `:`, `?` e `¿`).

### 9. Exemplo com F3 Customizado (CodeBlock) e Picture

O campo [38] (F3) também aceita um **CodeBlock** que recebe o objeto `oGet`, e [42] aceita uma picture personalizada:

```advpl
//-- F3 customizado (CodeBlock recebe o objeto oGet)
aAdd(aPergs, {,,"Consulta Custom ?",,,,"C",10,0,,"G",,,,,,,,,,,,,,,,,,,,,,,,,,,{|oGet| MsgInfo("F3 Custom") }})

//-- Picture personalizada
aAdd(aPergs, {,,"Ano / Mês",,,,"C",06,0,,"G",,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,"@R 9999 / 99"})
```

Se a picture não for informada para um campo numérico, ela é montada automaticamente a partir do tamanho e decimais (`@E 999,999.99`).

## 📚 Validações

### Validação por String
```advpl
aAdd(aPergs, {,,"Campo",,,,"C",10,0,,"G","NaoVazio().And.ExistCpo('SA1')"})  //-- [12] cValid
```

### Validação por CodeBlock
```advpl
aAdd(aPergs, {,,"Campo",,,,"C",10,0,,"G",{|| !Empty(MV_PAR01)}})  //-- [12] bValid
```

## 🆘 Sistema de Help

O Help pode ser informado na posição **[41]** de três formas, e é exibido em um **painel na parte inferior da tela**, atualizado conforme o campo que recebe o foco. Também é acessível pelo help do campo (**F1**), que mostra o nome das variáveis e o código da validação associada.

- Se **nenhuma pergunta** possuir help (e não houver Range), o painel é ocultado automaticamente.
- Perguntas do tipo **Range** sempre exibem um texto de ajuda explicando a sintaxe (intervalos, valores únicos, aspas).

### Help Simples (Array de textos)
```advpl
aAdd(aPergs, {,,"Campo",,,,"C",10,0,,"G",,,,,,,,,,,,,,,,,,,,,,,,,,,,,,{"Informe o código do cliente"}}) //-- [41] aHelp
```

### Help do Sistema
```advpl
aAdd(aPergs, {,,"Campo",,,,"C",10,0,,"G",,,,,,,,,,,,,,,,,,,,,,,,,,,,,,".SA1CODIGO."}) //-- [41] cHelp (código do help padrão)
```

> Se for informada uma string que não corresponda a um help do sistema, ela é usada como o próprio texto de ajuda.

## 🔗 Variáveis Vinculadas

A CXPergunte faz o vínculo entre o `MV_PAR##` e uma variável informada na posição **[13] (X1_VAR01)** ou, se esta estiver vazia, na **[18] (X1_VAR02)**. Enquanto a tela está aberta, qualquer alteração no `MV_PAR##` é refletida automaticamente na variável.

- O nome da variável vinculada é exibido ao lado do `MV_PAR##` no **tooltip** do campo e no **help (F1)**, no formato `variavelVinculada | MV_PAR##`
- Ao confirmar, as variáveis ficam com os valores informados; ao cancelar, voltam aos valores originais
- ⚠️ Limitação da função `VarRef()`: apenas **um par** de variáveis é vinculado por pergunta (`MV_PAR##` + uma variável)
- As variáveis devem estar declaradas (ex.: `Private`) antes da chamada

## 👤 Perfil de Usuário

Por padrão (`lUseProf = .T.`), as respostas são salvas no perfil do usuário (`FwProfile`) ao confirmar a tela e recuperadas na próxima execução.

- A chave do perfil é composta pelo **nome do fonte** + **grupo de perguntas** (`ucPergunta`) + usuário
- Perguntas do tipo `S` (texto simples) **não são salvas**
- Valores salvos incompatíveis (tipo diferente, texto maior que o tamanho atual ou opção de combo inexistente) são reinicializados com o valor padrão
- Com `lUseProf = .F.`:
  - O grupo de perguntas (`ucPergunta`) **deixa de ser obrigatório** (não há chave de perfil para gravar)
  - Nenhuma resposta é carregada ou salva; a tela sempre inicia com os valores padrão definidos no array ([17] e [22] / pré-seleção [10] para Combo)

```advpl
//-- Não carrega/salva perfil: grupo de perguntas pode ser omitido
U_CXPergunte(, .T., "Parâmetros", ,,.F., aPergs)
```

## 🔄 Carregamento Automático do SX1

Se o array `aPergs` não for informado, a função carrega automaticamente as perguntas do SX1 (neste caso o grupo `ucPergunta` é obrigatório):

```advpl
//-- Carrega perguntas do grupo "MATA010" do SX1
If U_CXPergunte("MATA010", .T., "Cadastro de Produtos")
    //-- Processamento...
EndIf
```

## ⚙️ Recursos Avançados

### Quebra de Linha no Título
```advpl
U_CXPergunte(cPerg, .T., cTitulo, ,,, aPergs, .T.) //-- lBreakLine = .T.
```

### Desabilitar Help
```advpl
U_CXPergunte(cPerg, .T., cTitulo, ,,, aPergs, .F., .F.) //-- lHasHelp = .F.
```

### Não Carrega Perguntas Salvas no Perfil de Usuário
```advpl
U_CXPergunte(cPerg, .T., cTitulo, ,,, aPergs, .F., .T., .F.) //-- lUseProf = .F.
```

### Apenas Carregar os Parâmetros (sem exibir a tela)
```advpl
U_CXPergunte(cPerg, .F., cTitulo, ,,, aPergs) //-- ulAsk = .F. (retorna .F., apenas carrega os MV_PAR##)
```

### Tamanho Conforme Grupo de Campos (SXG)
Quando informado um grupo de campos na posição **[40]**, o tamanho do parâmetro pode ser ajustado conforme o tamanho definido no SXG.

### Tela
- Largura dos campos calculada dinamicamente conforme tipo, tamanho, picture e maior opção do combo
- Área com barra de rolagem quando há muitas perguntas
- O primeiro parâmetro recebe o foco automaticamente ao abrir; **ESC** cancela
- Seleção de arquivo/diretório lembra o último diretório utilizado pelo usuário e valida a existência do arquivo (quando `lAbrir = .T.`)

### Idiomas
O idioma é obtido por `FwRetIdiom()` (`pt-br`, `es`; demais usam Inglês). Descrições e opções de combo não informadas em Espanhol/Inglês assumem o texto em Português.

### Conflito com a função `CXPergunta`
Se o primeiro parâmetro for um **array** (chamada de outra função de mesmo prefixo), a CXPergunte repassa a chamada para `U_CXPergunta`.

## 🔍 Range - Funcionalidade Especial

O tipo Range ('R') permite definir intervalos e listas:
- **Intervalos**: `001-005;010-015`
- **Valores únicos**: `001;003;007`
- **Misto**: `001-005;007;010-015`

Exemplo de range de centros de custo:
```
'001001'-'001010';'002001';'003001'-'003005'
```

- Conteúdos que já possuam hífen devem ser envolvidos em **aspas simples** (ex.: `'000001-01'-'000004-09';000006`)
- Valor inicial do Range: posição **[22] (X1_CNT02)**
- Campo da expressão (usado pelo `U_CXMakeExp`): posição **[17] (X1_CNT01)**
- Ao selecionar valores por uma consulta F3 (ex.: `XM0`), cada código retornado é **acrescentado** ao conteúdo com `;` automaticamente
- Também funciona em conjunto com as seleções multi-opções (`F3 = COMBO` e `F3 = CHAVE=Descrição;...`)

## 🔧 CXMakeExp - Parser de Parâmetros para Expressões SQL/AdvPL

### 📋 Descrição
A função `U_CXMakeExp` é uma ferramenta avançada de conversão de parâmetros do tipo RANGE em expressões SQL ou AdvPL, funcionando de forma análoga às funções padrão `MakeSqlExpr()` e `MakeAdvplExpr()` do Protheus, para uso em conjunto com a função CXPergunte().

### ✨ Funcionalidades Principais

#### 🎯 **Conversão Inteligente de Parâmetros**
- **Tipo RANGE**: Processa parâmetros de usuário do tipo "R" (Range)
- **Dupla Sintaxe**: Gera tanto expressões SQL quanto AdvPL
- **Parser Avançado**: Interpreta sintaxe complexa de ranges e listas

#### 🔍 **Tipos de Expressão Suportados**

**1. Lista de Valores (IN)**
```advpl
// Entrada: '000001;000003;000005'
// SQL:     CAMPO IN ('000001','000003','000005')  
// AdvPL:   CAMPO $ "'000001','000003','000005'"
```

**2. Intervalos (BETWEEN)**  
```advpl
// Entrada: '000001-000005;000010-000015'
// SQL:     CAMPO BETWEEN '000001' AND '000005' 
//          OR CAMPO BETWEEN '000010' AND '000015'
// AdvPL:   (CAMPO >= '000001' .AND. CAMPO <= '000005') 
//          .OR. (CAMPO >= '000010' .AND. CAMPO <= '000015')
```

**3. Sintaxe Mista**
```advpl
// Entrada: '000001-000005;000007;000010-000012;000015'  
// Combina BETWEEN e IN na mesma expressão
```

### 🚀 Como Usar

#### Sintaxe Básica
```advpl
U_CXMakeExp(aPergs, lSQL)
```

#### Parâmetros
- **aPergs** (Array): Array de parâmetros utilizado no CXPergunte()
- **lSQL** (Logical): 
  - `.T.` = Gera expressão SQL
  - `.F.` = Gera expressão AdvPL

#### Exemplo Prático
```advpl
//-- Configuração do parâmetro (nome do campo em [17] X1_CNT01)
aPergs := {}
aAdd(aPergs, {,,"Filiais ?",,,,"C",90,0,,"R",,,,,,"SA1.A1_FILIAL"})

//-- Usuário digita: '01-05;07;10-12'
MV_PAR01 := '01-05;07;10-12'

//-- Chamada da função
U_CXMakeExp(aPergs, .T.) // Para SQL

//-- Resultado em MV_PAR01:
// ( SA1.A1_FILIAL IN ('07') 
//   OR SA1.A1_FILIAL BETWEEN '01' AND '05' 
//   OR SA1.A1_FILIAL BETWEEN '10' AND '12' )
```

> ⚠️ A `U_CXMakeExp` **substitui** o conteúdo do `MV_PAR##` pela expressão gerada. Execute-a **uma única vez** após o retorno da `U_CXPergunte`, pois uma segunda chamada tentaria converter a própria expressão.

### 🔧 Funcionalidades Técnicas

#### **Parser Inteligente de String**
- **Aspas de Proteção**: Suporta valores entre aspas simples
- **Delimitadores**: Usa `;` para separar valores e `-` para ranges  

#### **Gerenciamento de Variáveis**
- **Múltiplas Variáveis**: Preenche MV_PAR + variáveis auxiliares ([13] X1_VAR01 e [18] X1_VAR02)
- **Sincronização**: Mantém todas as variáveis vinculadas atualizadas
- **Flexibilidade**: Suporta campos customizados via nX1_CNT01

#### **Tratamento de Casos Especiais**  
- **Parâmetro Vazio**: Retorna expressão sempre verdadeira
  - SQL: `( 1 = 1 ) /*-- CAMPO SEM FILTRO --*/`
  - AdvPL: `AllwaysTrue()`
- **Validação de Tipo**: Processa apenas parâmetros tipo 'R' que tenham o campo informado em [17]

### 📊 Estrutura de Dados

#### Array de Parâmetros (aPergs)
```advpl
//-- Estrutura esperada (compatível com SX1)
aPergs[nX][nX1_GSC]    //-- Tipo do parâmetro ('R' para Range)
aPergs[nX][nX1_CNT01]  //-- Nome do campo para a expressão  
aPergs[nX][nX1_VAR01]  //-- Variável auxiliar 1 (opcional)
aPergs[nX][nX1_VAR02]  //-- Variável auxiliar 2 (opcional)
```

### ⚡ **Vantagens sobre Funções Padrão**

| Recurso | MakeSqlExpr() | CXMakeExp() |
|---------|---------------|-------------|
| **Múltiplas Variáveis** | ❌ | ✅ |
| **Expressão Vazia** | ❌ | ✅ |
| **Dual Output** | ❌ | ✅ |

### 🎯 Casos de Uso Típicos

#### **1. Relatórios com Filtros Avançados**
```advpl
//-- Filtro de filiais: '01-05;SP01;RJ01-RJ05'  
//-- Filtro de produtos: 'A001-A999;B500;C100-C200'
```

#### **2. Consultas Dinâmicas**
```advpl  
//-- Query gerada automaticamente com filtros complexos
cQuery := "SELECT * FROM SA1 WHERE " + MV_PAR01
```

#### **3. Processamento Batch**
```advpl
//-- Validação AdvPL em loops  
If &(MV_PAR01) // Expressão gerada pela função
    //-- Processa registro
EndIf
```

### 🛡️ **Tratamento de Erros e Validações**

- ✅ **Validação de Tipo**: Verifica se parâmetro é tipo 'R'
- ✅ **Campo Obrigatório**: Valida presença do campo em nX1_CNT01  
- ✅ **Sintaxe Segura**: Parser robusto contra caracteres especiais
- ✅ **Fallback**: Expressão padrão para casos vazios

### 📈 **Performance e Otimização**

- **SQL Otimizado**: Gera expressões que aproveitam índices

---

### 💡 **Exemplo Completo de Implementação**

```advpl
User Function ExemploRange()

    //-- Declaração de Variáveis ----------------------------------------------
    Local aPergs := {}                              AS Array
	Local cPerg  := 'ExemploRange'                  AS Character
    
    //-- Configura parâmetros
//                03                     07 08 09 11  12              14    17            18   22  24     29     34     38      41
//                Descrição              Tp Tm Dc GCS Validacao       D1    Cnt1          D2  Cnt2 D3     D4     D5     F3      Hlp
	aAdd(aPergs,{,,'Filiais ?',,,,'C',90,0,,'R','NaoVazio()','cFiliais','',,,'RA_FILIAL',,'',,,'',,'',,,,,'',,,,,'',,,,'XM0',,,'.RHFILIAL.'})	//RANGE
	
	If .Not. U_CXPergunte(cPerg,.T.,'Informe os parâmetros de filtro',,,,aPergs)
		Return
	EndIf	
	
	U_CXMakeExp(aPergs,.T./*lSQL*/)	//-- Converte os parâmetros tipo RANGE em expressão SQL ou ADVPL
    
    // MV_PAR01 agora contém a expressão SQL, ex.:
    // "( RA_FILIAL IN ('07') OR RA_FILIAL BETWEEN '01' AND '05' ... )"
    
    // Usa na query
    cQuery := "SELECT * FROM " + RetSqlName('SRA') + " SRA "
    cQuery += "WHERE " + MV_PAR01
    
Return
```

## 🧰 CXSetMVValue - Alterar Parâmetro sem Abrir a Tela

### 📋 Descrição
A função `U_CXSetMVValue` é análoga à função padrão `SetMVValue()`, para funcionar em conjunto com a `CXPergunte`. Ela altera o valor de um parâmetro e **grava o novo valor no perfil do usuário**, sem exibir a tela de perguntas.

### Sintaxe
```advpl
U_CXSetMVValue(aPergs, cVar, uValue, cPerg)
```

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `aPergs` | Array | Mesmo array de perguntas usado na `U_CXPergunte` (obrigatório) |
| `cVar` | Caractere | Nome da variável do parâmetro (ex.: `'MV_PAR02'`) (obrigatório) |
| `uValue` | Variante | Novo valor do parâmetro |
| `cPerg` | Caractere | Grupo de perguntas. Obrigatório apenas se `aPergs[1][1]` estiver vazio |

### Exemplo
```advpl
//-- Altera o MV_PAR02 do grupo "VAR01" e salva no perfil do usuário
U_CXSetMVValue(aPergs, 'MV_PAR02', Date(), 'VAR01')
```

> O estado das variáveis públicas (`MV_PAR##`, etc.) é preservado (`SaveInter()` / `RestInter()`): apenas o perfil do usuário é atualizado, e o novo valor será carregado na próxima chamada da `U_CXPergunte` com o mesmo grupo.

## 📄 Licença

Este software é fornecido "TAL COMO ESTÁ", sem garantia de qualquer tipo. Use por sua conta e risco.

---