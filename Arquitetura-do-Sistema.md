# Relatório de Arquitetura do Sistema: CuidaBem

## Descrição Geral
O **CuidaBem** é um sistema desenvolvido para ajudar os usuários a gerenciar horários de medicação. Ele oferece notificações baseadas em horários configurados e, futuramente, incluirá alertas sobre a quantidade de medicamentos disponível.

- **Objetivo Principal**: Proporcionar uma solução confiável para organizar e monitorar horários de medicação.
- **Público-Alvo**:
  - Idosos.
  - Jovens e pessoas de meia-idade responsáveis por gerenciar suas próprias medicações ou de familiares.

---

## Arquitetura do Sistema

### Backend
- **Linguagem**: Desenvolvido em **Java**.
- **Banco de Dados**: Utiliza **PostgreSQL** para armazenar informações sobre usuários, medicamentos e horários.
- **APIs RESTful**: Expostas para permitir a comunicação e troca de dados com outros sistemas.

---

## Funcionamento do Backend
1. **Cadastro de Dados**:
   - Usuários podem registrar informações como nome do medicamento, horários e dosagens.
2. **Armazenamento**:
   - Todos os dados são salvos no banco de dados PostgreSQL.
3. **Processamento de Lembretes**:
   - A lógica de notificação é gerenciada pelo backend, baseada nos horários armazenados.

---

## Planejamento Futuro
- Implementar funcionalidade para alertar sobre medicamentos próximos de acabar.
- Refinar APIs para facilitar integrações futuras.
