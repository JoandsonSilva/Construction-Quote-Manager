# 🧱 Construction Quote Manager

Sistema web para criação, organização e acompanhamento de orçamentos para profissionais da construção civil.

---

## 📌 Sobre o projeto

O **Construction Quote Manager** nasceu da observação de um problema real enfrentado por profissionais autônomos da construção civil.

Atualmente, muitos orçamentos são realizados manualmente, utilizando calculadora, anotações, experiência profissional e cálculos feitos no próprio celular.

Esse processo funciona, mas pode:

* consumir tempo;
* dificultar a organização;
* gerar inconsistências nos cálculos;
* dificultar o acompanhamento dos serviços;
* tornar mudanças no orçamento difíceis de controlar.

A proposta deste projeto é desenvolver uma aplicação simples e acessível que ajude profissionais da construção civil a organizar informações do cliente, calcular custos, registrar orçamentos e acompanhar serviços aprovados.

> O objetivo não é substituir a experiência do profissional, mas fornecer uma ferramenta que facilite sua tomada de decisão.

---

## 🎯 Problema identificado

Durante a criação de um orçamento, o profissional precisa considerar diversas variáveis:

* tipo de serviço;
* metragem;
* complexidade;
* distância até o cliente;
* deslocamento;
* combustível;
* desgaste do veículo;
* necessidade de ajudantes;
* prazo;
* condições do local;
* trabalho interno ou externo;
* trabalho em altura;
* situações de risco;
* responsabilidade pela compra dos materiais;
* orçamento disponível do cliente.

Atualmente, boa parte dessas informações é analisada manualmente, sem um registro estruturado.

Outro problema importante ocorre quando o cliente solicita alterações depois que o serviço já foi combinado.

Essas mudanças podem alterar:

* tempo de execução;
* quantidade de material;
* quantidade de profissionais;
* custo;
* prazo;
* valor final.

---

## 👷 Usuário principal

O usuário inicialmente considerado para o projeto é um profissional autônomo da construção civil.

Entre os serviços realizados estão:

* hidráulica;
* reformas;
* construção e reforma de paredes;
* banheiros;
* instalação de pisos;
* tetos;
* serviços internos;
* serviços externos;
* demolição ou abertura de paredes;
* encanamento;
* construção de lajes;
* serviços gerais de construção civil.

Como muitos profissionais utilizam principalmente o smartphone durante o trabalho, a aplicação deverá ser desenvolvida pensando inicialmente em uma experiência **mobile first**.

---

## 🔎 Como o processo funciona atualmente

O orçamento é realizado principalmente de forma manual.

O fluxo atual é aproximadamente:

1. conversar com o cliente;
2. entender o serviço necessário;
3. avaliar o local;
4. verificar metragem;
5. avaliar complexidade;
6. considerar a distância;
7. calcular custos;
8. definir o valor da mão de obra;
9. enviar o orçamento pelo WhatsApp;
10. aguardar aprovação;
11. organizar o serviço junto aos demais trabalhos já agendados.

Os cálculos são realizados utilizando principalmente:

* experiência profissional;
* cálculo mental;
* calculadora do celular.

---

## 💵 Formas de cobrança

O profissional trabalha principalmente com dois modelos.

### Valor por metro quadrado

Exemplo:

```text
Quantidade de m² × valor por m²
```

### Empreitada

Um valor fechado é definido para execução completa do serviço.

Normalmente o profissional principal não trabalha cobrando diária.

Entretanto, dependendo do serviço, pode ser necessária a contratação de um ou mais ajudantes, que podem receber por diária.

---

## 💰 Fatores que podem alterar o orçamento

### 📍 Distância

Serviços realizados em locais mais distantes podem ter custos adicionais devido a:

* combustível;
* tempo de deslocamento;
* desgaste do veículo;
* depreciação do veículo.

---

### ⚙️ Complexidade

A complexidade do serviço também pode alterar o valor.

Exemplos:

* trabalho em altura;
* locais de difícil acesso;
* situações de risco;
* periculosidade;
* instalação de materiais de alto valor;
* maior responsabilidade durante a execução;
* necessidade de técnicas específicas.

---

### 👷 Equipe

Alguns serviços podem exigir ajudantes.

Nesse caso, o orçamento deverá considerar:

* quantidade de ajudantes;
* quantidade estimada de dias;
* valor da diária;
* custo total da equipe.

Exemplo:

```text
2 ajudantes
×
3 dias
×
R$ 150 por diária

=

R$ 900 de custo com ajudantes
```

---

## 🧱 Materiais

Existem dois cenários principais.

### Cliente compra os materiais

Esse é o cenário preferencial.

O cliente fica responsável pela compra dos materiais necessários para o serviço.

Isso reduz riscos financeiros para o profissional.

### Profissional compra os materiais

Também pode acontecer mediante acordo.

Nesse cenário, deverá existir clareza sobre:

* materiais necessários;
* valor disponível;
* responsabilidade pela compra;
* possíveis custos adicionais.

O profissional não deverá ser responsável por visitar diversas lojas procurando constantemente o menor preço.

---

## 🔄 Mudanças de escopo

Um dos principais problemas identificados acontece quando o cliente solicita alterações durante a execução.

Exemplo:

```text
Orçamento original:

Reforma de banheiro
+
Troca de piso

Durante o serviço:

Cliente solicita também
troca do encanamento.
```

Nesse cenário, existe uma mudança no escopo.

Uma futura funcionalidade poderá permitir:

* registrar a solicitação;
* manter o orçamento original;
* calcular o serviço adicional;
* gerar uma revisão;
* manter histórico das alterações.

---

## 🧮 Modelo inicial de cálculo

Não existirá inicialmente uma fórmula única para todos os serviços.

Cada orçamento poderá considerar diferentes componentes.

```text
Valor base do serviço
        +
Metragem
        +
Complexidade
        +
Deslocamento
        +
Ajudantes
        +
Custos adicionais
        =
Valor estimado
```

O profissional continuará tendo controle sobre o valor final.

A aplicação deverá funcionar como uma **ferramenta de apoio à decisão**, e não como substituição da experiência profissional.

---

# 🚀 MVP

A primeira versão será propositalmente simples.

O objetivo é validar se a aplicação realmente facilita a criação e organização de orçamentos.

## Funcionalidades

* [ ] Login do profissional
* [ ] Cadastro de clientes
* [ ] Criação de orçamento
* [ ] Seleção do tipo de serviço
* [ ] Descrição do serviço
* [ ] Registro da metragem
* [ ] Cobrança por m²
* [ ] Cobrança por empreitada
* [ ] Registro da distância
* [ ] Registro da complexidade
* [ ] Inclusão de ajudantes
* [ ] Inclusão de custos adicionais
* [ ] Cálculo interno
* [ ] Definição do valor final
* [ ] Salvamento do orçamento
* [ ] Alteração do status do orçamento

---

## 📋 Status do orçamento

Os orçamentos poderão possuir os seguintes estados:

```text
Rascunho
Enviado
Aguardando resposta
Aprovado
Recusado
Em execução
Concluído
```

Fluxo esperado:

```text
Rascunho
   ↓
Enviado
   ↓
Aguardando resposta
   ↓
Aprovado
   ↓
Em execução
   ↓
Concluído
```

Também poderá ocorrer:

```text
Aguardando resposta
        ↓
     Recusado
```

---

# 📱 Fluxo da aplicação

```text
LOGIN
  │
  ▼
DASHBOARD
  │
  ▼
NOVO ORÇAMENTO
  │
  ▼
CLIENTE
  │
  ▼
SERVIÇO
  │
  ▼
CONDIÇÕES DO SERVIÇO
  │
  ▼
CUSTOS
  │
  ▼
CÁLCULO
  │
  ▼
VALOR FINAL
  │
  ▼
SALVAR
```

---

# 📊 Dashboard

O dashboard poderá apresentar:

* quantidade de orçamentos;
* orçamentos enviados;
* orçamentos aguardando resposta;
* orçamentos aprovados;
* orçamentos recusados;
* serviços em execução;
* serviços concluídos.

Exemplo:

```text
---------------------------------

        DASHBOARD

Orçamentos          15

Aguardando           4

Aprovados            6

Em execução          2

Concluídos           3

---------------------------------

      + NOVO ORÇAMENTO

---------------------------------

Orçamentos recentes

#001 - João Silva
Aprovado

#002 - Carlos Santos
Aguardando resposta

#003 - Maria Oliveira
Em execução

---------------------------------
```

---

# 🧱 Estrutura inicial dos dados

## User

```text
id
name
email
password
created_at
```

---

## Client

```text
id
name
phone
address
city
created_at
```

---

## Service

```text
id
name
description
pricing_type
base_price
```

---

## Quote

```text
id

client_id

service_id

description

pricing_type

area

price_per_square_meter

distance

complexity

helpers_quantity

helpers_daily_price

helpers_days

transport_cost

additional_costs

estimated_value

final_value

status

notes

created_at
```

---

# 🛠 Tecnologias planejadas

## Front-end

* React
* JavaScript
* HTML
* CSS

## Back-end

* Python
* FastAPI

## Banco de dados

Inicialmente:

* SQLite

Possível evolução:

* PostgreSQL

## Versionamento

* Git
* GitHub

---

# 🔌 API planejada

Exemplos iniciais de endpoints.

## Clientes

```http
POST /clients
```

```http
GET /clients
```

```http
GET /clients/{id}
```

```http
PUT /clients/{id}
```

---

## Orçamentos

```http
POST /quotes
```

```http
GET /quotes
```

```http
GET /quotes/{id}
```

```http
PUT /quotes/{id}
```

```http
DELETE /quotes/{id}
```

---

# 📱 Mobile First

Um dos principais requisitos do projeto será a simplicidade.

A aplicação será desenvolvida pensando inicialmente no uso pelo celular.

Serão priorizados:

* botões grandes;
* navegação simples;
* poucos campos por etapa;
* formulários objetivos;
* textos claros;
* baixa quantidade de elementos por tela;
* rápido preenchimento.

O objetivo é permitir que o profissional consiga utilizar a aplicação inclusive durante uma visita ao cliente.

---

# 🧪 Validação com usuário real

O projeto poderá ser testado com um profissional real da construção civil.

Serão observados pontos como:

* facilidade para criar um orçamento;
* tempo necessário para preenchimento;
* clareza das informações;
* campos difíceis de entender;
* informações que estão faltando;
* informações desnecessárias;
* facilidade de utilização pelo celular.

O feedback será utilizado para evolução do sistema.

---

# 🗺 Roadmap

## Fase 1 — Descoberta e planejamento

* [x] Identificar um problema real
* [x] Conversar com um usuário potencial
* [x] Entender o processo atual
* [x] Identificar formas de cobrança
* [x] Identificar fatores que alteram o preço
* [x] Identificar problemas no processo
* [ ] Definir regras iniciais do MVP
* [ ] Criar fluxo das telas
* [ ] Criar wireframes

---

## Fase 2 — Front-end

* [ ] Criar projeto React
* [ ] Criar estrutura de páginas
* [ ] Criar tela de login
* [ ] Criar dashboard
* [ ] Criar cadastro de cliente
* [ ] Criar formulário de orçamento
* [ ] Criar tela de visualização do orçamento
* [ ] Criar layout responsivo

---

## Fase 3 — Back-end

* [ ] Criar projeto Python
* [ ] Configurar FastAPI
* [ ] Criar API de clientes
* [ ] Criar API de orçamentos
* [ ] Configurar banco de dados
* [ ] Criar persistência
* [ ] Integrar React com API

---

## Fase 4 — Regras de negócio

* [ ] Implementar cálculo por metro quadrado
* [ ] Implementar orçamento por empreitada
* [ ] Implementar custo de deslocamento
* [ ] Implementar custo de ajudantes
* [ ] Implementar complexidade
* [ ] Implementar custos adicionais
* [ ] Permitir ajuste manual do valor final

---

## Fase 5 — Validação

* [ ] Testar aplicação com usuário
* [ ] Registrar feedback
* [ ] Identificar problemas
* [ ] Melhorar usabilidade
* [ ] Revisar regras de cálculo
* [ ] Corrigir problemas encontrados

---

# 🔮 Possíveis evoluções

As funcionalidades abaixo **não fazem parte do MVP inicial**.

Elas poderão ser avaliadas posteriormente.

* geração de orçamento em PDF;
* compartilhamento pelo WhatsApp;
* agenda de serviços;
* calendário;
* controle de ajudantes;
* controle financeiro;
* despesas;
* histórico de clientes;
* cadastro de materiais;
* histórico de alterações;
* revisão de orçamento;
* relatórios;
* indicadores;
* PWA;
* funcionamento offline;
* autenticação avançada;
* múltiplos profissionais;
* gestão de equipe;
* acompanhamento de serviços;
* registro de mudanças de escopo.

---

# 🎓 Objetivos de aprendizado

Além de resolver um problema real, o projeto será utilizado para consolidar conhecimentos em:

* React;
* JavaScript;
* desenvolvimento front-end;
* Python;
* FastAPI;
* APIs REST;
* banco de dados;
* autenticação;
* modelagem de dados;
* regras de negócio;
* Git;
* GitHub;
* UX;
* UI;
* desenvolvimento responsivo;
* levantamento de requisitos;
* validação com usuário;
* desenvolvimento baseado em problemas reais.

---

# 💡 Motivação

Este projeto parte de uma ideia simples:

> **Tecnologia não precisa tornar o trabalho mais complicado. Ela deve reduzir tarefas repetitivas e ajudar profissionais a tomar decisões melhores.**

A proposta é transformar um processo atualmente realizado utilizando experiência profissional, cálculos manuais, calculadora e mensagens em uma ferramenta simples, organizada e acessível.

---

# 📌 Status

🟡 **Em desenvolvimento — planejamento e levantamento de requisitos.**

## Próxima etapa

Criar os primeiros wireframes e definir as regras de negócio utilizadas para calcular um orçamento.

---

## 📚 Aprendizados esperados

Ao final do projeto, a intenção é conseguir explicar não apenas **como o sistema foi desenvolvido**, mas também:

* qual problema foi identificado;
* como o usuário trabalha atualmente;
* quais requisitos foram levantados;
* quais decisões técnicas foram tomadas;
* como as regras de negócio foram modeladas;
* como front-end e back-end se comunicam;
* como os dados são armazenados;
* quais problemas surgiram durante o desenvolvimento;
* como o usuário validou a solução;
* quais melhorias poderiam ser realizadas no futuro.
