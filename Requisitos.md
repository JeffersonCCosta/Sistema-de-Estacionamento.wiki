# Requisitos

## 🧩 Histórias de Usuário (User Stories)

1. **Cadastro de veículo**
   - *Como* atendente, *quero* cadastrar placa/modelo/cor *para* controlar o fluxo.
   - **Status:** Entregue ✅ (validado)

2. **Listar veículos cadastrados**
   - *Como* atendente, *quero* visualizar todos os veículos *para* consulta rápida.
   - **Status:** Entregue ✅

3. **Listar veículos sem entrada**
   - *Como* atendente, *quero* ver veículos ainda sem entrada *para* registrar a entrada.
   - **Status:** Entregue ✅

4. **Registrar entrada com data/hora escolhida**
   - *Como* atendente, *quero* escolher a data/hora *para* registrar entradas retroativas.
   - **Status:** Entregue ✅

5. **Listar veículos sem saída**
   - *Como* atendente, *quero* ver veículos que ainda não saíram *para* finalizar atendimento.
   - **Status:** Entregue ✅

6. **Registrar saída com data/hora escolhida**
   - *Como* atendente, *quero* escolher a data/hora *para* registrar saídas retroativas.
   - **Status:** Entregue ✅

7. **Autenticação (Login)**
   - *Como* usuário, *quero* fazer login e receber um token *para* acessar telas protegidas.
   - **Status:** Entregue ✅

8. **Busca por placa**
   - *Como* atendente, *quero* buscar veículo por placa *para* agilizar o atendimento.
   - **Status:** Entregue ✅

## 🔧 Requisitos Não Funcionais
- **Arquitetura:** Camadas (Controller, Service, Repository, Domain/DTO, Security).
- **Segurança:** JWT no login; token guardado no `localStorage`; rotas protegidas validam `Authorization: Bearer <token>`.
- **CORS:** Autorizado para `http://127.0.0.1:5501` e origens locais (durante desenvolvimento).
- **Banco:** JPA/Hibernate com `JpaRepository`.
- **Qualidade de código:** Coesão de serviços, repositórios por entidade, DTOs para entrada/saída.
- **UX:** Feedbacks visuais (mensagens flutuantes de sucesso/erro).


***
🔗 Seção Anterior: [Gestão do Projeto](./Home) <br>
🔗 Próxima seção: [Gestão do Projeto](https://github.com/JeffersonCCosta/Sistema-de-Estacionamento/wiki/Gest%C3%A3o-do-Projeto)  
