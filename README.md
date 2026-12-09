
<!-- HEADER -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:2563EB,100:7C3AED&height=220&section=header&text=RPG%20Combat%20Manager&fontSize=42&fontColor=F8FAFC&animation=fadeIn&fontAlignY=35&desc=Sistema%20de%20Gerenciamento%20de%20Combates%20de%20RPG&descAlignY=55&descSize=16"/>

<div align="center">

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![SortableJS](https://img.shields.io/badge/SortableJS-2563EB?style=for-the-badge)
![Lucide](https://img.shields.io/badge/Lucide-F56565?style=for-the-badge&logo=lucide&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

![Tipo](https://img.shields.io/badge/Projeto-Pessoal-2563EB?style=flat-square)
![Categoria](https://img.shields.io/badge/Categoria-Front--end-7C3AED?style=flat-square)
![Sistema](https://img.shields.io/badge/RPG-Dungeons%20%26%20Dragons-DC2626?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-06B6D4?style=flat-square)
![Status](https://img.shields.io/badge/Deploy-Online-22C55E?style=flat-square)

<br/>

[![Acessar aplicação](https://img.shields.io/badge/Acessar_Aplicação-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white)](https://sistema-combate-rpg.vercel.app/)

</div>

## 📖 Sobre o projeto

O **RPG Combat Manager** é uma aplicação web desenvolvida para auxiliar mestres de RPG de mesa no gerenciamento de personagens e no acompanhamento das mecânicas de jogo durante suas sessões.

O projeto surgiu da necessidade de centralizar informações que normalmente são controladas manualmente, como pontos de vida, ordem de iniciativa, condições dos personagens, capacidade de carga e conversão de moedas fictícias.

Inspirada nas mecânicas de Dungeons & Dragons e na campanha A Mina Perdida de Phandelver, a aplicação reúne ferramentas que simplificam a administração das sessões e reduzem a necessidade de cálculos manuais.

A solução foi desenvolvida com HTML5, CSS3 e JavaScript puro, sem a utilização de frameworks front-end, explorando recursos nativos do navegador e bibliotecas externas para aprimorar a experiência do usuário.

## 🎯 Objetivos

- Facilitar o gerenciamento de sessões de RPG de mesa.
- Centralizar informações dos personagens.
- Automatizar cálculos relacionados às mecânicas do jogo.
- Reduzir a necessidade de controles manuais.
- Organizar a ordem de iniciativa de maneira intuitiva.
- Desenvolver uma interface temática e interativa.
- Aplicar conhecimentos de JavaScript puro na resolução de uma necessidade prática.

## ✨ Principais funcionalidades

### Gerenciamento de personagens

- Cadastro dinâmico de personagens.
- Remoção de personagens.
- Personalização de nomes.
- Definição de pontos de vida máximos.
- Gerenciamento de pontos de vida temporários.
- Cadastro de capacidade de carga.
- Upload de imagens para personalização dos tokens.
- Utilização de tokens padrão.
- Atualização dinâmica das informações.

### Ordem de iniciativa

- Reorganização dos personagens por drag and drop.
- Alteração manual da ordem dos participantes.
- Integração com a biblioteca SortableJS.
- Animações durante a reorganização dos elementos.

### Mecânicas de jogo

- Controle de pontos de vida atuais e máximos.
- Gerenciamento de pontos de vida temporários.
- Processamento de alterações nos atributos dos personagens.
- Aplicação de modificadores previstos nas regras do jogo.
- Controle dos limites dos valores.
- Atualização imediata dos indicadores na interface.

### Condições dos personagens

- Indicadores visuais de condições.
- Ativação e desativação individual dos marcadores.
- Utilização de ícones interativos.
- Acompanhamento simultâneo de diferentes personagens.

### Gerenciamento de carga

- Cadastro da carga atual.
- Definição da capacidade máxima.
- Adição e remoção de valores.
- Cálculo automático de sobrecarga.
- Indicadores visuais por nível de sobrecarga.
- Atualização dinâmica dos valores.

### Conversor de moedas

- Conversão entre cinco moedas fictícias de Dungeons & Dragons.
- Utilização de taxas de conversão predefinidas.
- Processamento automático dos valores.
- Validação de entradas numéricas.
- Exibição imediata dos resultados.

## 🧠 Regras de negócio

O projeto implementa regras específicas relacionadas ao universo do RPG, utilizando JavaScript para automatizar cálculos e atualizar o estado dos personagens.

| Regra | Comportamento |
|---|---|
| Pontos de vida | Controle dos valores atuais e máximos. |
| PV temporários | Gerenciamento independente dos pontos de vida convencionais. |
| Modificadores | Aplicação de condições previstas nas mecânicas do jogo. |
| Capacidade de carga | Comparação entre carga atual e capacidade máxima. |
| Sobrecarga | Classificação visual de acordo com os limites definidos. |
| Condições | Ativação e desativação de indicadores individuais. |
| Conversão monetária | Conversão automática entre moedas fictícias. |

### Indicadores de sobrecarga

O sistema utiliza uma classificação visual baseada na relação entre a carga atual e a capacidade máxima cadastrada.

| Classificação | Limite | Indicador |
|---|---|---|
| Normal | Até 100% | ⚪ Padrão |
| Sobrecarga nível 1 | Acima de 100% até 150% | 🟡 Amarelo |
| Sobrecarga nível 2 | Acima de 150% até 200% | 🟠 Laranja |
| Sobrecarga nível 3 | Acima de 200% | 🔴 Vermelho |

### Sistema monetário

O conversor utiliza a moeda de cobre como unidade de referência para realizar os cálculos.

| Moeda | Abreviação | Equivalência em cobre |
|---|---|---:|
| Platina | PL | 1.000 |
| Ouro | PO | 100 |
| Electrum | PE | 50 |
| Prata | PP | 10 |
| Cobre | PC | 1 |

## 🛠️ Tecnologias utilizadas

### Front-end

| Tecnologia | Aplicação |
|---|---|
| HTML5 | Estruturação da aplicação |
| CSS3 | Estilização e organização visual |
| JavaScript | Lógica, interatividade e regras de negócio |
| DOM API | Manipulação dinâmica dos elementos |
| FileReader API | Leitura local das imagens dos personagens |

### Bibliotecas externas

| Tecnologia | Aplicação |
|---|---|
| SortableJS 1.15 | Reorganização de elementos por drag and drop |
| Lucide | Ícones interativos |
| Font Awesome 6.5 | Elementos iconográficos |
| Animate.css 4.1 | Animações da interface |
| Google Fonts | Personalização tipográfica |

### Ferramentas e infraestrutura

| Tecnologia | Aplicação |
|---|---|
| Git | Controle de versão |
| GitHub | Gerenciamento do código-fonte |
| Vercel | Hospedagem e deploy |

## 🏗️ Arquitetura e organização

A aplicação utiliza uma arquitetura client-side, executando sua lógica diretamente no navegador, sem depender de um servidor back-end ou banco de dados.

A organização do projeto separa a estrutura HTML, a estilização CSS, os recursos visuais e a lógica JavaScript.

### Estrutura do projeto

```text
sistema-combate-rpg/
├── assets/
│   └── Recursos visuais e tokens
├── styles/
│   └── main.css
├── index.html
├── script.js
└── README.md
```

### Visão geral da arquitetura

```mermaid
flowchart TD
    A[Usuário] --> B[Interface HTML e CSS]
    B --> C[Eventos JavaScript]
    C --> D[Gerenciamento de personagens]
    C --> E[Regras de jogo]
    C --> F[Gerenciamento de carga]
    C --> G[Conversão monetária]
    C --> H[SortableJS]
    D --> I[Manipulação do DOM]
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J[Atualização da interface]
```

## ⚡ Recursos nativos do JavaScript

O projeto foi desenvolvido sem frameworks como React, Vue ou Angular, utilizando diretamente recursos da linguagem e APIs disponibilizadas pelo navegador.

| Recurso | Aplicação |
|---|---|
| Event Listeners | Captura de interações do usuário |
| DOM Manipulation | Criação, alteração e remoção de elementos |
| FileReader | Processamento local de imagens |
| Template Literals | Construção dinâmica de componentes HTML |
| Data Attributes | Armazenamento de atributos dos personagens |
| ClassList API | Controle de estados visuais |
| Math API | Cálculos e controle de limites |
| Objetos JavaScript | Organização das taxas de conversão |

## 🔄 Fluxo de gerenciamento de personagens

```mermaid
flowchart TD
    A[Preencher formulário] --> B[Processar informações]
    B --> C{Possui token personalizado?}
    C -->|Sim| D[Processar imagem com FileReader]
    C -->|Não| E[Utilizar token padrão]
    D --> F[Criar elemento do personagem]
    E --> F
    F --> G[Adicionar ao DOM]
    G --> H[Associar eventos]
    H --> I[Verificar indicadores]
    I --> J[Disponibilizar personagem na interface]
```

## 🎨 Interface e experiência do usuário

A interface foi desenvolvida com uma identidade visual inspirada no universo de fantasia medieval e nas sessões de RPG de mesa.

Entre os recursos utilizados estão:

- Cards individuais para os personagens.
- Tokens personalizados.
- Formulários interativos.
- Indicadores visuais de estado.
- Ícones representativos das funcionalidades.
- Animações de entrada.
- Reorganização por drag and drop.
- Atualização de informações sem recarregar a página.
- Tipografia temática.

## 💡 Diferenciais técnicos

- Desenvolvimento com JavaScript puro.
- Manipulação dinâmica do DOM.
- Gerenciamento de estados da interface.
- Criação dinâmica de componentes HTML.
- Implementação de regras de negócio.
- Processamento de imagens com FileReader API.
- Integração com bibliotecas externas.
- Implementação de drag and drop.
- Cálculos automatizados.
- Indicadores visuais baseados em condições.
- Arquitetura client-side.
- Deploy de aplicação estática na Vercel.

## 📚 Conhecimentos aplicados

O desenvolvimento deste projeto possibilitou a aplicação e o aprofundamento de conhecimentos em:

- Desenvolvimento front-end.
- JavaScript.
- HTML5 e CSS3.
- Manipulação do DOM.
- Programação orientada a eventos.
- Estruturas condicionais.
- Funções e objetos JavaScript.
- Gerenciamento de estados.
- Implementação de regras de negócio.
- Processamento de arquivos no navegador.
- Integração com bibliotecas externas.
- Desenvolvimento de interfaces interativas.
- Experiência do usuário.
- Resolução de problemas.
- Versionamento de código.
- Deploy de aplicações web.

## 🚀 Execução local

### Pré-requisitos

- Navegador web moderno.
- Git, caso deseje clonar o repositório.
- Conexão com a internet para carregar as bibliotecas externas.

### Clonagem do repositório

```bash
git clone https://github.com/fernandalarocca/sistema-combate-rpg.git
cd sistema-combate-rpg
```

### Inicialização

Como a aplicação utiliza HTML, CSS e JavaScript puro, não é necessário instalar dependências com npm ou configurar um servidor back-end.

Abra o arquivo `index.html` diretamente no navegador ou utilize um servidor de desenvolvimento local, como a extensão Live Server do Visual Studio Code.

## ⚠️ Limitações atuais

- As alterações realizadas durante uma sessão não possuem persistência permanente.
- Os dados são reinicializados ao recarregar a página.
- Algumas bibliotecas externas são carregadas por CDN.
- A aplicação não possui autenticação de usuários.
- Não há sincronização de informações entre dispositivos.

## 🔮 Possibilidades de evolução

- Persistência de dados com LocalStorage ou IndexedDB.
- Salvamento e carregamento de sessões.
- Gerenciamento de múltiplas campanhas.
- Cadastro permanente de personagens.
- Importação e exportação de dados em JSON.
- Histórico de alterações.
- Contador automático de rodadas.
- Organização automática por iniciativa.
- Gerenciamento personalizado de condições.
- Rolador virtual de dados.
- Temas personalizáveis.
- Internacionalização.
- Testes automatizados.
- Implementação como Progressive Web App (PWA).
- Desenvolvimento de uma API para persistência de dados.

## 🎲 Motivação pessoal

Além do interesse pelo desenvolvimento de software, também sou entusiasta de RPG de mesa.

Este projeto surgiu da combinação desses dois interesses, utilizando a programação para solucionar dificuldades encontradas durante sessões de jogo e transformar tarefas manuais em funcionalidades automatizadas.

A aplicação representa uma experiência prática de identificação de necessidades, levantamento de requisitos, implementação de regras de negócio e desenvolvimento de uma solução voltada ao usuário final.

## 🌍 Deploy

A aplicação está publicada na Vercel e pode ser acessada pelo endereço:

**[sistema-combate-rpg.vercel.app](https://sistema-combate-rpg.vercel.app/)**

## 📌 Aviso

Este é um projeto pessoal e independente, inspirado nas mecânicas de Dungeons & Dragons.

O projeto não possui vínculo oficial com a Wizards of the Coast. As marcas, personagens e demais propriedades intelectuais de terceiros pertencem aos seus respectivos titulares.

## 👩‍💻 Autora

**Fernanda Larocca**

Desenvolvedora de Software | Analista de Sistemas

[![GitHub](https://img.shields.io/badge/GitHub-0F172A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/fernandalarocca)
[![Portfólio](https://img.shields.io/badge/Portfólio-2563EB?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-nu-steel-35.vercel.app/)

---

<div align="center">

  <sub>Desenvolvido por Fernanda Larocca.</sub>

  <br/>

  <sub>JavaScript • HTML5 • CSS3 • SortableJS • RPG</sub>

  <br/><br/>

  <sub>🎲 Transformando necessidades do mundo dos RPGs em soluções através da tecnologia.</sub>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:2563EB,100:7C3AED&height=120&section=footer"/>
