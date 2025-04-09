# SISTEMA DE RESERVA DE RESTAURANTE  

## Engenharia de Software  

### 05P  

**Nome** | **RA**  
--- | ---  
Matteo Porcare | 10418276
Tomy Goldberg Boimel | 10417109
Fernando Cavaleiro Paiva | 10416608

---

**SÃO PAULO**  
**01/2025**  


# Objetivo  

Atualmente, muitos restaurantes enfrentam desafios relacionados à gestão eficiente de reservas de mesa. O processo manual de anotações de reservas por telefone ou presencialmente é propenso a erros, como duplicidade de reservas, falta de controle de mesas disponíveis e ausência de um registro consolidado de clientes. Esses problemas impactam negativamente a experiência do cliente, gerando insatisfação, e podem também resultar em perda de receita para o restaurante.  

Além disso, a ausência de um sistema integrado dificulta a coleta de dados valiosos sobre padrões de reserva, como horários mais movimentados, preferências dos clientes e frequência de retorno. Essa lacuna impede que os restaurantes desenvolvam estratégias mais personalizadas e eficazes para melhorar sua operação e fidelizar clientes.  

O sistema de reserva de mesa a ser desenvolvido será uma solução digital completa e intuitiva para atender às necessidades dos restaurantes e de seus clientes, como:  

- **Reserva online**: os clientes poderão reservar mesas diretamente no site ou aplicativo do restaurante, visualizando em tempo real a disponibilidade de mesas.  
- **Gestão de mesas**: o sistema permitirá ao restaurante monitorar e gerenciar facilmente a ocupação de mesas, prevenindo overbooking.  
- **Notificações e lembretes**: envio automatizado de confirmações de reservas, lembretes e notificações em caso de alterações.  
- **Perfil de clientes**: registro de dados dos clientes, como preferências, histórico de reservas e feedbacks, para possibilitar um atendimento personalizado.  

---

# Necessidade de Negócio  

O sistema de reservas de restaurante busca resolver desafios tanto para clientes quanto para os próprios restaurantes.  

- **Para os clientes**: ele facilita o processo de reserva, oferecendo uma plataforma intuitiva onde podem visualizar a disponibilidade de mesas, reservar, alterar ou cancelar suas reservas com praticidade e em tempo real. Além disso, elimina a necessidade de telefonemas e garante maior comodidade, melhorando a experiência geral.  

- **Para os restaurantes**: o sistema proporciona uma gestão centralizada e eficiente das reservas, prevenindo conflitos de horários e overbookings. Recursos como notificações automáticas para os clientes e relatórios analíticos ajudam na organização e planejamento diário, além de melhorar a comunicação. Com isso, o sistema otimiza o funcionamento e promove uma experiência mais fluida e agradável para todas as partes envolvidas.  

---

# Visão Atual do Negócio  
<img width="596" alt="Captura de tela 2025-03-19 221722" src="https://github.com/user-attachments/assets/654ccaa9-6cf4-4385-9fea-66412fc0fe39" />

## Contexto de Negócio e Processos  

Atualmente, o processo de criação e atualização de reservas no sistema apresenta um alto número de tarefas e exige a intervenção de um ator que, em muitos casos, poderia ser substituído pelo próprio cliente. Essa dependência desnecessária acaba aumentando o tempo de resposta, impactando negativamente a experiência do usuário e reduzindo a eficiência operacional do sistema.  

Dessa forma, identifica-se uma oportunidade de otimização, onde a automação de certas etapas e a maior autonomia do cliente na gestão de suas reservas podem tornar o processo mais ágil, intuitivo e eficiente. A eliminação de tarefas redundantes e a modernização do fluxo de reserva contribuirão para um atendimento mais dinâmico, redução de atrasos e melhor aproveitamento dos recursos do sistema.  

Esse aprimoramento busca não apenas agilizar o processo, mas também reduzir a necessidade de intervenção manual, garantindo uma experiência mais fluida para o cliente e um funcionamento mais otimizado para o sistema de reservas.  

---

# Modelo de Negócio Proposto  
<img width="911" alt="modeloNegocioProposto" src="https://github.com/user-attachments/assets/e8a924d7-ca77-403c-b4d1-d5541b224ac1" />


## Diagrama de Classes de Domínio  

![image](https://github.com/user-attachments/assets/ba9a6efe-9c90-47eb-82e1-cd3e7c1192d2)

| Nome da Classe         | Descrição                                                                 |
|------------------------|-------------------------------------------------------------------------|
| **Usuário**            | Representa o cliente da plataforma, responsável por realizar reservas e avaliações. |
| **Restaurante**        | Representa o restaurante disponível na plataforma para reservas, contendo informações como nome, endereço e categoria. |
| **Mesa**              | Representa uma mesa dentro de um restaurante, indicando número, capacidade e disponibilidade. |
| **Reserva**           | Registra uma reserva feita por um usuário em um restaurante, associando uma mesa e um status da reserva. |
| **Pagamento**         | Representa o pagamento realizado por uma reserva, incluindo valor, status e método de pagamento. |
| **Avaliação**         | Permite que os usuários avaliem restaurantes, atribuindo uma nota e um comentário. |
| **InstituicaoPagamento** | Representa a entidade financeira que processa os pagamentos, aplicando taxas e autorizando transações. |

---

## Diagrama de Caso de Uso


