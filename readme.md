# Aula 2 LWCs: Compondo interfaces

Composição é como um mosaico. Cada tesela é simples sozinha, mas transformadora no conjunto.

![Salesforce Mosaic](./traihead_mosaic.png)

## Sumário
- [Introdução](#introdução)
  - [O que é componentização?](#o-que-é-componentização)
  - [O que são componentes?](#o-que-são-componentes)
  - [Principais Vantagens da componentização](#principais-vantagens-da-componentização)
  - [Principais Desafios](#principais-desafios)
  - [Por que Lightning Web Components?](#por-que-lightning-web-components)
- [Criação](#criação)
  - [Prepare o ambiente](#prepare-o-ambiente)
  - [Crie um Lightning Web Component](#crie-um-lightning-web-component)
- [Composição](#composição)
  - [Arquivos Obrigatórios](#arquivos-obrigatórios)
    - [HTML (`nomeDoComponente.html`)](#html-nomedocomponentehtml)
    - [JavaScript (`nomeDoComponente.js`)](#javascript-nomedocomponentejs)
    - [XML (`nomeDoComponente.js-meta.xml`)](#xml-nomedocomponentejs-metaxml)
  - [Arquivos opcionais](#arquivos-opcionais)
    - [CSS (`nomeDoComponente.css`)](#css-nomedocomponentecss)
    - [Controller Apex (`NomeDoComponente.cls`)](#controller-apex-nomedocomponentecls)
    - [Teste (`nomeDoComponente.test.js`)](#teste-nomedocomponentetestjs)
    - [Módulos Extras JavaScript](#módulos-extras-javascript)
      - [Helper (`nomeDoComponenteHelper.js`)](#helper-nomedocomponentehelperjs)
      - [Utils (`utils.js`)](#utils-utilsjs)
- [Expondo o Componente na UI do Salesforce](#expondo-o-componente-na-ui-do-salesforce)
- [Conceitos Fundamentais](#conceitos-fundamentais)
  - [Decorators](#decorators)
    - [@api](#api)
    - [@track](#track)
    - [@wire](#wire)
  - [Getters and Setters](#getters-and-setters)
    - [Getter (get)](#getter-get)
    - [Setter (set)](#setter-set)
- [Trazendo Dados do Salesforce](#trazendo-dados-do-salesforce)
  - [Lightning Data Service](#lightning-data-service)
  - [Chamadas Apex](#chamadas-apex)
    - [@wire](#wire-1)
    - [Chamadas Imperativas](#chamadas-imperativas)
- [Troubleshooting](#troubleshooting)
- [Comunicação](#comunicação)
  - [Pai para Filho](#pai-para-filho)
  - [Filho para pai](#filho-para-pai)
  - [Irmão para Irmão](#irmão-para-irmão)
  - [Componentes sem parentesco (LMS)](#componentes-sem-parentesco-lms)
  - [LWCs e Flexcards (Pub/Sub)](#lwcs-e-flexcards-pubsub)
- [Gerenciamento de Estados](#gerenciamento-de-estados)
  - [Lidando com Erros](#lidando-com-erros)
  - [Lidando com Loading](#lidando-com-loading)
  - [Lifecycle Hooks - Onde o filho chora e a mãe não vê](#lifecycle-hooks---onde-o-filho-chora-e-a-mãe-não-vê)
    - [Guia de Bolso dos principais Lifecycle Hooks:](#guia-de-bolso-dos-principais-lifecycle-hooks)
- [👋 Sobre o autor](#-sobre-o-autor)

## Introdução
Lightning Web Components (LWCs) são a nova geração de componentes da plataforma Salesforce, construídos com padrões modernos da Web. Lançados em 2019, eles trouxeram mais desempenho, produtividade e uma forma mais inteligente de montar interfaces. Mas, como tudo na tecnologia, eles não surgiram do nada — fazem parte de uma longa jornada da engenharia de software baseada na ideia de componentização.

### O que é componentização?
O conceito de componentização nasceu lá atrás, em 1968, com Doug McIlroy, que já imaginava um futuro onde programas seriam montados como peças encaixáveis. A ideia é simples, mas poderosa: dividir uma aplicação em partes menores chamadas componentes, cada uma responsável por uma função específica. Esses pedacinhos têm vida própria — guardam sua lógica, seu estilo e seu comportamento. Resultado? Mais organização, manutenção mais fácil e um desenvolvimento com menos dor de cabeça.

### O que são componentes?
Componentes são como pequenos blocos de LEGO da interface: você pode usar um, repetir outro várias vezes, encaixar todos em um quebra-cabeça maior e construir algo incrível. Frameworks modernos como React, Angular, Vue e até o próprio Salesforce adoram essa abordagem porque ela deixa tudo mais flexível, eficiente e intuitivo.

Para visualizar isso, pense em uma bicicleta. Ela é formada por várias partes: pneus, freios, pedais, guidão, banco… Cada peça tem uma função própria, mas juntas elas criam algo muito maior e mais útil. É exatamente isso que fazemos com componentes ao montar interfaces.

### Principais Vantagens da componentização
- **Reutilização de código:** Componentes podem ser reutilizados em diferentes partes da aplicação ou até mesmo em diferentes projetos, economizando tempo e esforço de desenvolvimento.
- **Manutenção facilitada:** Alterações podem ser feitas em um componente específico sem afetar o restante da aplicação, tornando a manutenção mais simples e segura.
- **Escalabilidade:** Aplicações construídas com componentes podem ser facilmente escaladas, adicionando ou removendo componentes conforme necessário.
- **Testabilidade:** Componentes independentes podem ser testados isoladamente, facilitando a identificação e correção de bugs.

### Principais Desafios
- **Complexidade de comunicação:** A comunicação entre componentes pode se tornar complexa, especialmente em aplicações grandes com muitos componentes interdependentes.
- **Estado Global:** Cada componente tem seu estado local, mas às vezes precisamos de estado compartilhado (por exemplo, usuário logado, carrinho de compras). Planejar onde guardar esse estado (contextos, stores, bancos de dados) exige cuidado.
- **Definição de Granularidade:** Decidir o tamanho adequado de cada componente é um desafio arquitetural. Componentes muito pequenos (atomizados) tornam a aplicação fragmentada demais, exigindo muitas ligações; componentes muito grandes perdem reusabilidade. Segundo especialistas, é preciso equilíbrio: cada componente deve ter propósito único, mas não ser tão fino que gere overhead de manutenção
- **Curva de aprendizado:** Cada framework tem seus jeitos e ferramentas. Migrar de Visualforce ou Aura para LWC, por exemplo, exige adaptação.

> 💡 Componentes permitem dividir a UI em partes reutilizáveis, organizadas, independentes e fáceis de manter.

### Por que Lightning Web Components?

Aqui entra a magia do Salesforce. Os LWCs pegam todos esses conceitos modernos e os aplicam usando padrões nativos da Web, como Custom Elements e Shadow DOM. Isso faz com que eles sejam leves, rápidos, seguros e totalmente alinhados com o que existe de mais atual na tecnologia.

Quem aprende LWC hoje não está aprendendo “só Salesforce”: está aprendendo como a Web moderna realmente funciona. Está entrando em um ecossistema onde tudo é pensado em termos de eficiência, reaproveitamento e organização — exatamente as mesmas habilidades usadas pelos maiores frameworks do mundo.

Mãos à massa!

## Criação

### Prepare o ambiente
1. Instale o Salesforce CLI: https://developer.salesforce.com/tools/salesforcecli
```bash
npm install @salesforce/cli --global
```
2. Atualize o Salesforce CLI:
```bash
sf update
```
3. Instale o Visual Studio Code: https://code.visualstudio.com/
4. Instale a extensão Salesforce Extension Pack no VS Code.
5. Crie um projeto Salesforce DX:
    * No VSCode, abra o Command Palette com Ctrl+Shift+P (Windows) ou Cmd+Shift+P (macOS).
    * Digite `SFDX: Create Project` para filtrar os comandos fornecidos pelas Extensões Salesforce.
6. Autentique em sua org Salesforce
    * No Command Palette, digite `SFDX: Authorize an Org` e selecione o comando.

### Crie um Lightning Web Component
1. No Command Palette, digite `SFDX: Create Lightning Web Component` e selecione o comando.
2. Dê um nome ao componente seguindo a convenção camelCase (ex: myFirstLwc).
3. Escolha o diretório onde o componente será criado (geralmente `force-app/main/default/lwc`).
4. Após a criação, você verá três arquivos principais:
    - myFirstLwc.html
    - myFirstLwc.js
    - myFirstLwc.js-meta.xml

## Composição
### Arquivos Obrigatórios
#### HTML (`nomeDoComponente.html`)
**Função:** Define a **estrutura da interface** — o que aparece na tela.

Aqui você coloca:
- tags HTML
- data bindings
- directives (`if:true`, `for:each` etc.)

**Pense assim:** é o *esqueleto visual*.

#### JavaScript (`nomeDoComponente.js`)
**Função:** Controla o **comportamento e a lógica** do componente.

Aqui você:
- cria variáveis reativas (`@api`, `@track`)
- faz chamadas Apex
- trata eventos
- aplica lógica de negócios

**Pense assim:** é o *cérebro* do componente.

#### XML (`nomeDoComponente.js-meta.xml`)
**Função:** Configura como o componente aparece e pode ser usado dentro do Salesforce.

Aqui você define:
- targets (Record Page, Home Page, Flow, Experience Cloud)
- visibilidade
- permissões
- recebe propriedades externas

**Pense assim:** é o *RG* do componente.

### Arquivos opcionais

#### CSS (`nomeDoComponente.css`)
**Função:** Adiciona **estilo visual** ao componente.

**Dicas:**
- Evite usar, se possível, para manter a consistência com o tema Salesforce.
- Opte por SLDS (Salesforce Lightning Design System).

#### Controller Apex (`NomeDoComponente.cls`)
**Função:** Serve como ponte entre o LWC (lado cliente) e o banco de dados Salesforce (lado servidor).
Usa métodos anotados com `@AuraEnabled` para serem acessíveis pelo LWC.

**Dicas:**
- Não deve conter lógica, apenas servir de comunicação com outras camadas da arquitetura em Apex (Service, Helper, DAOs).
- Evite criação desnecessária, tente usar decorators `@wire` e componentes (como `<lightning-record-form>`) diretamente no LWC sempre que possível.

#### Teste (`nomeDoComponente.test.js`)
**Função:** Contém testes unitários para garantir que o componente funcione conforme esperado.

### Módulos Extras JavaScript
Eles podem existir para melhor organização e reaproveitamento de código, mas não são reconhecidos como partes oficiais da estrutura, e sim como módulos auxiliares importáveis.

Por não fazerem parte da estrutura oficial, não devem não podem conter decorators do LWC (@api, @wire, @track) porque apenas o arquivo principal é o “componente” e devem ser importados no arquivo principal.

Exemplos:
```javascript
// utils.js
export function convertStringToDate() {
    // lógica aqui
}
// nomeDoComponente.js
import { convertStringToDate } from './utils/utils.js';
```

Esses módulos podem ser criados dentro da pasta do componente ou em pastas compartilhadas.

Exemplos comum:
```bash
force-app/main/default/lwc/utils/
    ├── utils.js
    ├── utils.js-meta.xml
```

#### Helper (`nomeDoComponenteHelper.js`)
**Função:** Armazena funções auxiliares que podem ser usadas pelo componente principal.
Não funciona como Helper de Aura, mas sim como um módulo JavaScript padrão.

#### Utils (`utils.js`)
**Função:** Contém funções utilitárias genéricas que podem ser usadas em vários componentes

## Expondo o Componente na UI do Salesforce
O arquivo XML (`nomeDoComponente.js-meta.xml`) te dá super poderes para receber propriedades externas e controlar a visibilidade do componente, ao configurar como o componente será exposto na interface do Salesforce.

Meu XML favorito para exposição em páginas Lightning e Experience Cloud é este aqui:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>62</apiVersion>
    <isExposed>true</isExposed>
    <targets>
        <target>lightning__RecordPage</target>
        <target>lightning__AppPage</target>
        <target>lightning__HomePage</target>
        <target>lightningCommunity__Page</target>
        <target>lightningCommunity__Default</target>
    </targets>
    <targetConfigs>
        <targetConfig targets="lightning__HomePage,lightning__RecordPage,lightningCommunity__Default">
            <property name="currentDatasource" type="String" label="Selecione a fonte de dados:" description="Define a categoria dos menus e submenus da árvore." default="Produtos e Soluções" datasource="Produtos e Soluções, Segmentos Comerciais, Ambas Categorias"></property>
            <property name="recordId" type="String" label="Propriedade para receber o RecordId da URL" description="Não alterar." default="{!recordId}" datasource="{!recordId}"></property>
        </targetConfig>
    </targetConfigs>
</LightningComponentBundle>
```

Após configurado, você pode adicionar seu componente nos targets que definiu.

## Conceitos Fundamentais

### Decorators
São anotações especiais dentro de um LWC que modificam ou adicionam comportamentos a classes, propriedades ou métodos.
Para fazer o uso, você importa os decorators do módulo `lwc` e os aplica com o símbolo `@` antes do nome.

```javascript
import { LightningElement, api } from 'lwc';
export default class MyComponent extends LightningElement{
  @api message;
}
```
Principais Decorators:
#### @api
Torna uma propriedade ou método público, permitindo que outros componentes acessem ou modifiquem.
É usado para que o componente pai envie valores para o componente filho ou execute métodos do filho.

```javascript
import { api, LightningElement } from 'lwc';

export default class MeuComponente extends LightningElement {
    @api titulo; // propriedade pública
    @api recordId; // propriedade pública para receber o RecordId em Record Pages
}
```
#### @track (legado)
Torna propriedades reativas (em objetos complexos).
Hoje quase não é usado, porque todos os valores primitivos já são reativos por padrão desde da Spring ’20. Na prática, a recomendação atual é:
- Não usar `@track` em propriedades “normais” (strings, numbers, arrays, objetos simples).
- Preferir sempre reatribuir o objeto/array (novo spread/clone) em vez de mutar diretamente elementos internos.
- Deixar `@track` apenas para casos de legado ou edge cases em que você realmente não pode reatribuir a referência e precisa observar mudanças internas.

```javascript
@track dados = {
    nome: 'Gabriel',
    idade: 25
};
```

#### @wire
Conecta o componente a dados automaticamente
Permite chamar:
- Apex
- APIs do Salesforce
- Provedores de dados Lightning

E o framework atualiza tudo automaticamente quando os dados mudam.

Exemplo com Apex:
```javascript
import { wire, LightningElement } from 'lwc';
import buscarContatos from '@salesforce/apex/ContatoController.buscarContatos';

export default class ListaContatos extends LightningElement {
    @wire(buscarContatos) contatos;
}
```

### Getters and Setters
Em JavaScript (e, consequentemente, em LWC), getters e setters são formas de controlar como uma propriedade é lida (get) ou alterada (set).
Eles ajudam a criar comportamentos mais inteligentes e dinâmicos dentro do componente.

#### Getter (get)
Um getter funciona como uma propriedade calculada.
Toda vez que você acessa essa propriedade no HTML, o getter é executado e retorna um valor atualizado.

```javascript
get nomeFormatado() {
    return `${this.nome.toUpperCase()} ⭐`;
}
```

**Pulo do Gato** - Use getters para:
- Quando você precisa transformar dados antes de exibir
- Quando quer evitar lógica no template
- Quando um valor depende de outras propriedades

#### Setter (set)
Um setter permite interceptar quando uma propriedade recebe um valor.
Assim, você pode validar, transformar ou disparar ações toda vez que a propriedade muda.

```javascript
_nome;
set nome(valor) {
    this._nome = valor.trim(); // limpa espaços ao atribuir
}

get nome() {
    return this._nome;
}
```

**Pulo do Gato** - Use setters para:
- Para aplicar lógica sempre que um valor for atualizado
- Para validar entrada de dados
- Para manter consistência entre valores internos e externos

## Trazendo Dados do Salesforce
Existem várias formas de trazer dados do Salesforce para dentro do seu LWC. As mais comuns são:

### Lightning Data Service
O Lightning Data Service (LDS) é a forma mais simples e nativa de acessar dados do Salesforce sem escrever Apex.
Ele é seguro, rápido, usa cache automaticamente e respeita segurança (FLS, CRUD, sharing).

Para aplicar o LDS, basta usar o decorator `@wire` junto com funções utilitárias do módulo `lightning/ui*Api`.

Exemplos: https://developer.salesforce.com/docs/platform/lwc/guide/data-ui-api.html

Vantagens do LDS:
- Sem necessidade de Apex
- Respeita segurança nativa do Salesforce
- Usa cache para melhorar performance
- Fácil de usar com componentes padrão como `<lightning-record-form>`, `<lightning-record-view-form>`, etc.
- Reativo: atualiza automaticamente quando os dados mudam
- Menos código para manter

### Chamadas Apex
Quando o Lightning Data Service não atende às suas necessidades (lógica complexa, múltiplos objetos, operações específicas), você pode recorrer ao Apex.
Para chamar métodos Apex do LWC, você deve:
1. Anotar o método Apex com `@AuraEnabled(cacheable=true)` para chamadas de leitura (GET) ou `@AuraEnabled` para escrita (POST, PUT, DELETE).
2. Importar o método no arquivo JavaScript do LWC.
3. Usar `@wire` para chamadas reativas ou chamadas imperativas para controle total.

#### @wire
```javascript
import { LightningElement, api, wire } from 'lwc';
import { reduceErrors } from 'c/ldsUtils';
import getContactsBornAfter from '@salesforce/apex/ContactController.getContactsBornAfter';
export default class WireApexFunction extends LightningElement {
    @api minBirthDate;
    errors;
    @wire(getContactsBornAfter, { birthDate: '$minBirthDate' })
    wiredContacts({data, error}) {
        if (error)
            this.errors = reduceErrors(error);
    }
}
```

#### Chamadas Imperativas
```javascript
import { LightningElement, api, wire } from 'lwc';
import getContactsBornAfter from '@salesforce/apex/ContactController.getContactsBornAfter';
export default class CallApexImperative extends LightningElement {
    @api minBirthDate;
    handleButtonClick() {
        getContactsBornAfter({ //imperative Apex call
            birthDate: this.minBirthDate
        })
            .then(contacts => {
                //code to execute if related contacts are returned successfully
            })
            .catch(error => {
                //code to execute if related contacts are not returned successfully
            });
    }
}
```

## Troubleshooting
Existem técnicas e ferramentas avançadas para identificar e resolver problemas em seus LWCs. Porém, começando do básico: 

> 💞`console.log` é seu melhor amigo.

- Sempre que algo não sair como esperado, use logs para entender o que está acontecendo.
- Valide todas as váriaveis com `console.log` em pontos estratégicos do código.
- Adicione logs tanto no LWC para validar as informações que está enviando para o Apex, quanto no Apex para validar o que está chegando do LWC.
- Algumas variáveis vão exigir formatação para facilitar a leitura:

```javascript
console.log('Dados do usuário:', JSON.stringify(this.userData));
```

```java
System.debug('Dados do usuário: ' + JSON.serialize(userData));
```

**Pulo do Gato** - Apex (Developer Console) X LWC (Console do Dev Tools):
- Logs são muito essenciais tanto no lado cliente (LWC) quanto no lado servidor (Apex).
- Use o Developer Console do Salesforce para ver logs do Apex.
- Use o Console do Dev Tools do navegador (F12) para ver logs do LWC.

> 🚨 Delete todos os logs do LWC e do Apex antes de realizar deploy para produção. Não quer ser o responsável por tornar a nossa Org vulnerável a ataques, não é mesmo?

## Comunicação
Em Lightning Web Components, os componentes são isolados, o que é ótimo para organização, mas exige formas específicas de comunicação.

### Pai para Filho
O pai envia dados para o filho usando propriedades públicas marcadas com @api.

### Filho para pai
O filho emite um CustomEvent, e o pai escuta esse evento no HTML.

### Irmão para Irmão
Dois componentes irmãos não podem se falar diretamente, porque nenhum contém o outro.
A solução é subir a comunicação para o componente pai comum, que repassa a informação.

Fluxo: Irmão A → Pai → Irmão B

### Componentes sem parentesco (LMS)

> 🔎 Alto em **Vício e Praticidade**

Para componentes distantes mas dentro da mesma página existe um tipo de comunicação mais fácil que todas e viciante: 

O **Lightning Message Service (LMS)** é como um “correio interno” que envia mensagens entre componentes, mesmo se estiverem longe.

**Use com moderação** e somente quando necessário, porque é muito fácil criar dependências ocultas e difíceis de rastrear.

### LWCs e Flexcards (Pub/Sub)
Comunicar diferentes tipos de componentes (LWC e FlexCards) na mesma página pode ser um desafio, mas a abordagem Pub/Sub (Publicar/Assinar) oferece uma solução eficaz.
Nesse padrão, um componente "publica" uma mensagem quando algo acontece, e outros componentes "assinam" para receber essas mensagens e reagir a elas (muito parecido com o LMS).
Vocês explorarão esse padrão em detalhes na semana de OmniStudio.

## Gerenciamento de Estados

### Lidando com Erros
Sempre que fizer qualquer operação no LWC que possa falhar (chamadas Apex, manipulação de dados, etc.), implemente tratamento de erros robusto. Use blocos try-catch para capturar exceções e fornecer feedback ao usuário.
Não mostre exatamente ao usuário o erro cru, mas sim uma mensagem amigável (até para proteger a Org de inavasores).
Uma boa maneira é criar uma variável `error` para capturar quando um erro acontece, e usá-la para exibir um Salesforce Illustration no HTML:

```javascript
getFolderItemsByCategoryName({ categoryName: this.currentDatasource})
    .then((result) => {
        this.itemsMenuTree = result[0].items;
        this.error = false;
        this.isLoading = false;
    })
    .catch((error) => {
        console.error(error);
        this.error = error;
        this.isLoading = false;
    });
```
```html
<template if:true={error}>
    <lightning-card>
        <div class="slds-p-around_medium slds-text-align_center">
            <lightning-illustration
                alternative-text="Erro ao carregar dados"
                size="large"
                src="./error_illustration.svg">
            </lightning-illustration>
            <p class="slds-text-heading_medium slds-m-top_medium">
                Oops! Algo deu errado ao carregar os dados.
            </p>
            <p class="slds-text-body_regular">
                Por favor, tente novamente mais tarde.
            </p>
        </div>
    </lightning-card>
</template>
```

Referencia de Ilustrações Salesforce para erros:
https://www.lightningdesignsystem.com/2e1ef8501/p/759a28-illustrations/b/74b610

### Lidando com Loading
Uma boa prática é sempre informar ao usuário que uma operação está em andamento, especialmente se for algo que pode levar mais de alguns segundos. Use indicadores de carregamento (spinners) para melhorar a experiência do usuário ou ao menos desabilite botões e inputs enquanto a operação está em progresso.

```javascript
this.isLoading = true;
getFolderItemsByCategoryName({ categoryName: this.currentDatasource})
    .then((result) => {
        this.itemsMenuTree = result[0].items;
        this.isLoading = false;
    })
    .catch((error) => {
        console.error(error);
        this.error = error;
        this.isLoading = false;
    });
```

```html
<template if:true={isLoading}>
    <div class="slds-align_absolute-center slds-m-top_medium">
        <lightning-spinner alternative-text="Carregando" size="medium"></lightning-spinner>
    </div>
</template>
```

<br>

> 🚨 Não gerenciar o estado de loading pode causar incidentes críticos, como um usuário clicar várias vezes num botão e criar registros duplicados.

<br>

### Lifecycle Hooks - Onde o filho chora e a mãe não vê
Lifecycle Hooks são métodos especiais que o framework chama automaticamente em momentos importantes do ciclo de vida de um componente — como quando ele é criado, renderizado, atualizado ou removido da tela.

Eles permitem que você execute lógica no momento certo, como buscar dados, configurar listeners, inicializar variáveis ou limpar recursos.

```javascript
import { LightningElement } from 'lwc';
import buscarContatos from '@salesforce/apex/ContatoController.buscarContatos';

export default class MeuComponente extends LightningElement {
    contatos = [];
    erro;

    connectedCallback() {
        this.carregarContatos();
    }

    carregarContatos() {
        buscarContatos()        // chamada imperativa 🚀
            .then(result => {
                this.contatos = result;
            })
            .catch(error => {
                this.erro = error;
                console.error('Erro ao carregar contatos:', error);
            });
    }
}
```

#### Guia de Bolso dos principais Lifecycle Hooks
| Hook | Quando Acontece | O que Fazer | Vibe do Momento 🎭 |
|------|-----------------|-------------|---------------------|
| **constructor()** | Assim que o componente nasce | Inicializações rápidas | 👶 “Acabei de chegar, calma!” |
| **connectedCallback()** | Entrou na tela | Buscar dados, criar listeners | 🚪 “Oi gente, cheguei!” |
| **renderedCallback()** | Depois de renderizar (várias vezes) | Manipular o DOM | 🎨 “Tô me arrumando aqui…” |
| **disconnectedCallback()** | Saiu da tela | Limpar listeners e timers | 🏃 “Fui! Até mais!” |
| **errorCallback()** | Deu ruim num componente filho | Registrar e tratar erros | 🔥 “Calma, já estou resolvendo!” |

---

Com muito carinho,

🌈 Gabs Barboza & 🌸 Eve agradecem a sua participação nesse treinamento! Seguimos juntos compondo ideias incríveis, pecinha por pecinha, componente por componente.

![Us Mosaic](./eve_barb_mosaic.png)

## 👋 Sobre o autor
Olá! Meu nome é Gabriel Barboza 🌈, sou desenvolvedor de software e apaixonado por criar soluções que façam diferença na vida das pessoas.  
Tenho interesse especial em **inteligência artificial**, **Salesforce**, **impacto social** e projetos que unam tecnologia e propósito.

Gosto de aprender, compartilhar conhecimento e transformar ideias em algo útil, acessível e humano.  
Seja bem-vindo(a) a este treinamento em LWCs — espero que você encontre algo inspirador por aqui!

Ficou com alguma dúvida ou quer trocar uma ideia além?
- Email: gabriel.vbarboza@telefonica.com
- LinkedIn: https://www.linkedin.com/in/gabrieibarboza/
- GitHub: https://github.com/gabrieIbarboza
