# 🛠️ Análise e Projeto do Software

## Arquitetura
O sistema foi desenvolvido seguindo a arquitetura **Cliente-Servidor**.  

- **Frontend**: HTML, CSS e JavaScript (interface web simples e responsiva).  
- **Backend**: Spring Boot expondo uma **REST API** para gerenciamento de veículos e autenticação de usuários.  
- **Banco de Dados**: MySQL (utilizado para armazenamento persistente dos dados de usuários e veículos).  

### Fluxo Geral
1. O **usuário** interage com o frontend pelo navegador.  
2. As ações do usuário (cadastro, login, registrar entrada/saída, busca) são enviadas via **requisições HTTP** ao backend.  
3. O **Spring Boot** processa essas requisições, aplica regras de negócio e acessa o banco de dados.  
4. O **MySQL** armazena os dados de forma persistente e responde ao backend.  
5. O resultado da operação é retornado ao frontend, exibindo mensagens e atualizando a interface.  

<h3 align="center">
  Diagrama Arquitetural
</h3>
<p align="center">
  <img src="https://github.com/JeffersonCCosta/Sistema-de-Estacionamento/blob/main/docs/img/diagrama_arquitetura.png" alt="Diagrama Arquitetural" width="300">
</p>

## Componentes
- **Módulo de Autenticação** (login, geração e validação de tokens)  
- **Módulo de Cadastro** (CRUD de veículos)  
- **Módulo de Entrada/Saída** (controle de movimentação)  
- **Módulo de Listagem** (visualização de veículos ativos e histórico)  

<h3 align="center">
Diagrama de Classes
</h3>
<p align="center">
  <img src="https://github.com/JeffersonCCosta/Sistema-de-Estacionamento/blob/main/docs/img/diagrama_classes.png" alt="Diagrama Classes" width="500">
</p>

## Propriedades e Princípios
- **Coesão alta**: cada classe possui responsabilidade única.  
- **Baixo acoplamento**: comunicação feita por interfaces e repositórios.  
- **Segurança**: autenticação JWT implementada no backend.  

## Métricas de Código
- Tamanho médio das classes: 100–150 linhas  
- Complexidade ciclomática: baixa (até 5 por método)  
- Coesão: alta  
- Acoplamento: controlado  

***
🔗 Seção Anterior: [Gestão do Projeto](https://github.com/JeffersonCCosta/Sistema-de-Estacionamento/wiki/Gest%C3%A3o-do-Projeto) <br>
🔗 Próxima seção: [Conclusão](./Conclusão) 