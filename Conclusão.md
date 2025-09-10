# Conclusão

## 📘 Lições aprendidas
- Importância de **CORS** no dev local (127.0.0.1:5501 ↔ 8080).
- **Separação de camadas** facilita manutenção e testes.
- **DTOs** deixam contratos mais claros e evitam expor entidades diretamente.
- **JWT** no front exige atenção ao armazenamento (localStorage) e renovação/expiração.

## ⚠️ Dificuldades
- Diferenciar **rota com path param** (`/saida/{placa}`) vs **rota com DTO** (`/saida`) e manter consistência.
- Manuseio de `datetime-local` no front e serialização `LocalDateTime` no backend.
- Tratamento de erros e feedback na UI (mensagens flutuantes e UX de “clicar fora e fechar”).

***
🔗 Seção Anterior: [Análise e Projeto do Software](https://github.com/JeffersonCCosta/Sistema-de-Estacionamento/wiki/An%C3%A1lise-e-Projeto-do-Software) <br>
🔗 Próxima seção: [Home](./Home)