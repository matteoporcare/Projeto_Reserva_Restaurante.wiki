# SISTEMA DE RESERVA DE RESTAURANTE  

## Engenharia de Software  

### 05P  

**Nome** | **RA**  
--- | ---  
Matteo Porcare | 10418276
Tomy Goldberg Boimel | 10417109
Fernando Cavaleiro Paiva | 10416680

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
![image](https://github.com/user-attachments/assets/53db7789-33e9-4b22-854c-3345e9305623)

## Contexto de Negócio e Processos  

Atualmente, o processo de criação e atualização de reservas no sistema apresenta um alto número de tarefas e exige a intervenção de um ator que, em muitos casos, poderia ser substituído pelo próprio cliente. Essa dependência desnecessária acaba aumentando o tempo de resposta, impactando negativamente a experiência do usuário e reduzindo a eficiência operacional do sistema.  

Dessa forma, identifica-se uma oportunidade de otimização, onde a automação de certas etapas e a maior autonomia do cliente na gestão de suas reservas podem tornar o processo mais ágil, intuitivo e eficiente. A eliminação de tarefas redundantes e a modernização do fluxo de reserva contribuirão para um atendimento mais dinâmico, redução de atrasos e melhor aproveitamento dos recursos do sistema.  

Esse aprimoramento busca não apenas agilizar o processo, mas também reduzir a necessidade de intervenção manual, garantindo uma experiência mais fluida para o cliente e um funcionamento mais otimizado para o sistema de reservas.  

---

# Modelo de Negócio Proposto  
![image](https://github.com/user-attachments/assets/25fef952-bdbb-4241-9e27-13b52c12fca5)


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

![image](https://uml.planttext.com/plantuml/png/TLBBQiCm4BmR_0-BJ-qXXwQanvAGG4-1af0Fs5eRTuaUHf9Jsj9_xygMYniI7OHsTcRsWPOXee-TqMMXwHWXEl3Sl4TGxAcEx6nPX1FR5ZqQQB4-OKFx-Aa9KXvjesdAm3ewF-JnWu8paYsB7eMrPhAHnd17KhlpE86gbJ9iEKIFIiAxrMPxNm46a4Vo-Ii9rLvOP10K9IFoPmmLV9S5o1dkBb2DGQWxGirVw4TYqcmfOEzyM3zSq5_8awrP-1iEhRFynfeLYYZhGXRERmeFDWlSTCeiUxmfUzKOyUYy6LjRN51NPva4_HNJfxIUdtJbBSDizZmCznyGuaITmVarKFgKjUTWaQpBOabMzP_b5m00)

## Especificação do Cenário de Caso de uso

| Caso de Uso          | Criar Conta                     |
|----------------------|---------------------------------|
| Ator                 | Cliente e Restaurante           |
| Pré-condição         | Nenhuma                         |
| Fluxo básico         | 1. Ator acessa a opção "Criar Conta"               |
|                      | 2. Informa os dados obrigatórios                   |
|                      | 3. O sistema valida os dados e cria a conta       |
|                      | 4. O sistema confirma com uma mensagem de sucesso |
| Fluxo alternativo 1  | Dados inválidos - o sistema exibe mensagem de erro|
| Pós-condição         | Conta criada e usuário pode fazer login           |


| Caso de Uso          | Fazer Login                     |
|----------------------|---------------------------------|
| Ator                 | Cliente, Restaurante, ADM       |
| Pré-condição         | Conta previamente criada        |
| Fluxo básico         | 1. Ator informa e-mail e senha                   |
|                      | 2. O sistema valida as credenciais              |
|                      | 3. O sistema concede acesso ao usuário          |
| Fluxo alternativo 1  | Credenciais inválidas - sistema exibe erro      |
| Pós-condição         | Usuário autenticado na plataforma               |


| Caso de Uso          | Reservar Mesa                   |
|----------------------|---------------------------------|
| Ator                 | Cliente                         |
| Pré-condição         | Estar logado                    |
| Fluxo básico         | 1. Cliente escolhe restaurante e data/horário   |
|                      | 2. Visualiza mesas disponíveis                  |
|                      | 3. Seleciona uma mesa                         |
|                      | 4. O sistema reserva a mesa e confirma         |
| Fluxo alternativo 1  | Não há mesas disponíveis - sistema exibe mensagem|
| Pós-condição         | Reserva realizada                               |


| Caso de Uso          | Excluir Reserva                 |
|----------------------|---------------------------------|
| Ator                 | Cliente                         |
| Pré-condição         | Estar logado e ter reserva ativa|
| Fluxo básico         | 1. Cliente acessa suas reservas                  |
|                      | 2. Seleciona uma reserva                         |
|                      | 3. Confirma a exclusão                          |
|                      | 4. O sistema remove a reserva                   |
| Fluxo alternativo 1  | Reserva já não existe - sistema exibe erro     |
| Pós-condição         | Reserva excluída                               |


| Caso de Uso          | Ver Reservas                    |
|----------------------|---------------------------------|
| Ator                 | Cliente                         |
| Pré-condição         | Estar logado                    |
| Fluxo básico         | 1. Cliente acessa o menu de reservas            |
|                      | 2. O sistema exibe as reservas                  |
| Pós-condição         | Nenhuma                                       |


| Caso de Uso          | Consultar Cardápio              |
|----------------------|---------------------------------|
| Ator                 | Cliente                         |
| Pré-condição         | Estar logado                    |
| Fluxo básico         | 1. Cliente acessa restaurante                    |
|                      | 2. Seleciona “Ver cardápio”                     |
|                      | 3. O sistema exibe os itens cadastrados        |
| Pós-condição         | Nenhuma                                       |


| Caso de Uso          | Editar Perfil                   |
|----------------------|---------------------------------|
| Ator                 | Cliente                         |
| Pré-condição         | Estar logado                    |
| Fluxo básico         | 1. Cliente acessa o perfil                       |
|                      | 2. Modifica dados (ex: nome, senha)            |
|                      | 3. O sistema salva as alterações               |
| Pós-condição         | Dados atualizados                              |


| Caso de Uso          | Avaliar Restaurante             |
|----------------------|---------------------------------|
| Ator                 | Cliente                         |
| Pré-condição         | Estar logado e ter feito reserva|
| Fluxo básico         | 1. Cliente acessa reserva finalizada           |
|                      | 2. Seleciona opção de avaliar                  |
|                      | 3. Envia nota e comentário                     |
|                      | 4. O sistema registra a avaliação             |
| Pós-condição         | Avaliação armazenada                          |


| Caso de Uso          | Cadastrar Unidade               |
|----------------------|---------------------------------|
| Ator                 | Restaurante                     |
| Pré-condição         | Estar logado                    |
| Fluxo básico         | 1. Restaurante acessa opção "Cadastrar Unidade" |
|                      | 2. Informa nome, localização e horários        |
|                      | 3. O sistema salva os dados                    |
| Pós-condição         | Unidade cadastrada                              |


| Caso de Uso          | Gerenciar Unidade               |
|----------------------|---------------------------------|
| Ator                 | Restaurante                     |
| Pré-condição         | Estar logado e ter unidade cadastrada |
| Fluxo básico         | 1. Restaurante acessa unidade cadastrada        |
|                      | 2. Pode editar ou desativar unidade             |
| Pós-condição         | Dados da unidade atualizados                   |


| Caso de Uso          | Cadastrar Mapa das Mesas        |
|----------------------|---------------------------------|
| Ator                 | Restaurante                     |
| Pré-condição         | Estar logado e ter unidade cadastrada |
| Fluxo básico         | 1. Restaurante acessa unidade                 |
|                      | 2. Adiciona mesas com localização e capacidade |
|                      | 3. O sistema salva o mapa                     |
| Pós-condição         | Mapa de mesas cadastrado                        |


| Caso de Uso          | Gerenciar Mesas                 |
|----------------------|---------------------------------|
| Ator                 | Restaurante                     |
| Pré-condição         | Estar logado                    |
| Fluxo básico         | 1. Acessa o mapa de mesas                      |
|                      | 2. Edita ou remove mesas                      |
|                      | 3. O sistema atualiza as informações          |
| Pós-condição         | Mesas atualizadas                              |


| Caso de Uso          | Cadastrar Cardápio              |
|----------------------|---------------------------------|
| Ator                 | Restaurante                     |
| Pré-condição         | Estar logado                    |
| Fluxo básico         | 1. Acessa opção de cadastrar cardápio         |
|                      | 2. Informa pratos, descrição e preço          |
|                      | 3. O sistema salva os dados                   |
| Pós-condição         | Cardápio registrado                            |


| Caso de Uso          | Gerenciar Reservas              |
|----------------------|---------------------------------|
| Ator                 | Restaurante                     |
| Pré-condição         | Estar logado                    |
| Fluxo básico         | 1. Acessa painel de reservas                    |
|                      | 2. Visualiza, confirma ou cancela reservas     |
| Pós-condição         | Reservas atualizadas                            |


| Caso de Uso          | Visualizar Reservas             |
|----------------------|---------------------------------|
| Ator                 | Restaurante                     |
| Pré-condição         | Estar logado                    |
| Fluxo básico         | 1. Acessa menu de reservas                      |
|                      | 2. Filtra por data ou status                   |
|                      | 3. O sistema exibe os resultados               |
| Pós-condição         | Nenhuma                                        |


| Caso de Uso          | Gerar Relatórios                |
|----------------------|---------------------------------|
| Ator                 | Restaurante                     |
| Pré-condição         | Estar logado                    |
| Fluxo básico         | 1. Acessa seção de relatórios                  |
|                      | 2. Seleciona período de interesse             |
|                      | 3. O sistema exibe informações agregadas      |
| Pós-condição         | Relatório gerado                               |


| Caso de Uso          | Gerenciar Clientes              |
|----------------------|---------------------------------|
| Ator                 | ADM                             |
| Pré-condição         | Estar logado                    |
| Fluxo básico         | 1. ADM acessa gestão de clientes              |
|                      | 2. Visualiza, edita ou remove contas          |
| Pós-condição         | Clientes atualizados                            |


| Caso de Uso          | Gerenciar Restaurantes          |
|----------------------|---------------------------------|
| Ator                 | ADM                             |
| Pré-condição         | Estar logado                    |
| Fluxo básico         | 1. ADM acessa gestão de restaurantes         |
|                      | 2. Visualiza, edita ou remove contas         |
| Pós-condição         | Restaurantes atualizados                        |


| Caso de Uso          | Gerenciar Avaliações            |
|----------------------|---------------------------------|
| Ator                 | ADM                             |
| Pré-condição         | Estar logado                    |
| Fluxo básico         | 1. ADM acessa painel de avaliações           |
|                      | 2. Visualiza ou remove avaliações inadequadas |
| Pós-condição         | Avaliações moderadas                            |

![image](https://uml.planttext.com/plantuml/png/VLDDIyD04Bq7yXyMl0azw474WpJs0uHIf0Kluc5Cnh1qkrjcDm4h_feUFFNeByWVSpORsfgavX2IzzwyDxEP3Aq3SiLQnP5TIRq1WhMmxaCXtqccNGeSYiyu4dmzGBhAoHGw6nbbI5mau_7jvAOX3ML8WNXJh0pmr6ZN2oxb5iNLzH6Omnf5GXAuWQyuYgENorSn6DoBURKp2ymbDmYP4NVYKLVxL1glQN5U_aSwOZyIATj37BM4IU5GEva6vHIsI4APN6flV4fwyIIJ3dHcdf3UfM9z3P3OrEznrEAx_ajG9Uj1EIIelgiVj7qv2xH8fNUg1vMfxvy2w2SuiDs4XlJJfggezXdq1OoCjeMgUsqABDS-uo65s-hJjF9whK6dg4wg_0S8sCaCNTK_emHj_oH92Kes9nMUwnG71O5so0K7GJSXSFmTTaQWBkMPZ35QNebGCZEvALmS7R6kxUpS_lXbvgNXSOYupyBM9pX4dTL_t2y0)

---

## Protótipo

![1](https://github.com/user-attachments/assets/122d3d69-04f9-4f5a-8f7f-56d89953064a)
![2](https://github.com/user-attachments/assets/16a1d4cf-d960-4ece-9f22-4d4ee2fc98b7)
![3](https://github.com/user-attachments/assets/0d0840be-398e-4eae-99ef-eafca01afa72)
![4](https://github.com/user-attachments/assets/755be05e-d547-4458-87c9-11260782f4b3)










## Requisitos Funcionais

| ID RF | Descrição                    |
|-------|------------------------------|
| 1     | O cliente pode criar uma conta com e‑mail e senha, e fazer login e logout |
| 2     | O restaurante deve ter perfil próprio, com permissões para gerenciar mesas e configurações do estabelecimento |
| 3     | O cliente pode ver quais mesas estão livres em tempo real, escolhendo data, horário e número de pessoas |
| 4     | O sistema deve impedir reservas em horários ou mesas já ocupadas |
| 5     | O cliente pode fazer uma reserva informando data, horário, pessoas e preferências de mesa |
| 6     | O cliente pode mudar ou cancelar a reserva quando quiser, e o sistema atualiza a disponibilidade |
| 7     | O restaurante pode aceitar, recusar ou mudar reservas e avisar o cliente automaticamente |
| 8     | OO restaurante pode ver um mapa ou lista com o estado de cada mesa |
| 9     | O restaurante pode cadastrar, editar ou remover mesas, com detalhes como tamanho e localização |
|10     | O cliente recebe mensagens automáticas confirmando a reserva, com lembretes e avisos |
| 11    | O sistema guarda o histórico de reservas feitas, canceladas ou não comparecidas |
| 12    | O sistema registra preferências dos clientes e opiniões após a visita |
| 13    | O restaurante pode ver relatórios com horários mais cheios e taxas de faltas ou cancelamentos |
| 14    | Os relatórios podem ser baixados em PDF ou CSV |
| 15    | O sistema pode se conectar com calendários digitais |
| 16    | Pode haver integração com outros sistemas do restaurante, como o de vendas | 
| 17    | Painel com resumo do dia: reservas, mesas ocupadas e lembretes |
| 18    | O restaurante pode configurar regras, como horário de funcionamento e política de cancelamento |










## Requisitos Não Funcionais

| ID RF | Descrição                                                                       | Classificação                |
|-------|------------------------------|--------------------------------------------------|
| 1     | O sistema deve responder às ações em até 2 segundos | Desempenho |                              
| 2     | O sistema deve funcionar bem com pelo menos 500 contas acessando ao mesmo tempo | Escalabilidade |
| 3     | A arquitetura do sistema deve permitir expansão conforme a demanda de uso aumentar | Escalabilidade |
| 4     | O sistema deve permanecer disponível no mínimo 99,9% do tempo | Disponibilidade |
| 5     | O sistema deve tentar novamente operações falhas e adotar medidas alternativas quando necessário | Confiabilidade|
| 6     | As reservas devem ser processadas de forma segura e consistente, sem erros nos dados | Confiabilidade |
| 7     | A comunicação entre o sistema e os usuários deve ser protegida com protocolos seguros | Segurança |
| 8     | Armazenamento criptografado de dados sensíveis | Segurança |
| 9     | O sistema deve seguir leis de proteção de dados | Segurança |
| 10     | Controle de acesso baseado em papéis para isolar permissões de cliente e administrador | Segurança |
| 11     | A interface deve se ajustar corretamente a celulares, tablets e computadores | Usabilidade |
| 12     | O sistema deve ser acessível para pessoas com deficiência | Usabilidade | 
| 13     | As telas devem ser fáceis de usar, com validações em tempo real e mensagens de erro claras | Usabilidade |
| 14     | O sistema deve ser dividido em partes para facilitar manutenção e testes | Manutenibilidade |
| 15     | Deve ter documentação técnica e guias de uso para os administradores | Manutenibilidade | 
| 16     | Deve registrar problemas e monitorar o funcionamento | Manutenibilidade | 
| 17     | Suporte a diversos idiomas | Portabilidade |
| 18     | Deve poder ser instalado em diferentes servidores ou na nuvem | Portabilidade |
| 19     | Todas as ações importantes devem ser registradas para auditoria | Confiabilidade |
| 20     | O sistema deve fazer cópias de segurança todos os dias e estar preparado para falhas | Confiabilidade |

## Modelos de Interação
![image](https://uml.planttext.com/plantuml/png/TPB1JiCm38RlbVeErav5WXVO0MtgE2AXZHSmZM6MqgGuteHuUjmsj6ChfwRnvp-__sIJ54LFhIyBPVK4EyOFmHR14HpeyqIXOOGzeUTlb3qbaZC-KyAoA0jiD0hKdYaebKLdKjnmXq5XzKeUB_0LO89-xmhBI1s3IlIUP03dtsLyWFBwXkXYOlF5yIyyRVVEisTuU1nCmHgs3QM4Sc6xkYkBeMZGBx-6foz-usjiIV15oC8xakpGnRIaEGrfz25w6q6dY2lNTutICsTTkMujjV0j_X-yTIOV0ygE5FsHKjNQhTo3GyN5KwQuUdFep_DH-RlGbISV8xBIEqkB3SOneWq5Dxoq7m00)

![image](https://uml.planttext.com/plantuml/png/ZL9BJiCm4DrRyXsyJ2LwWInG-LIm0Q662mpE09OSEupj2d4ahi756ATfyo4Wf2picVURSJOX0iNKM2cYYHRLjO4NWWPKZQh2j_JrwRI1KjqWOJuH8qBhdNaorjJ0AFxkC42GGWhGqPFQ8Qic0XTHYfRrZJOjtzGZMkYnut8kNNaNoLkBzBCthUomzS6mZ_67fXGZGxK-7snKgIuqXW1qZD-WYnqj52if1Y2pnYAbshxpX7G2PFJVFZ61DHz0i_KKBZL8dUMPUlK477lkF9sVnIflULf-cQEg1l-Ba1GpTZV9P4CiU9c21igN1q_tdT18RvKdcrBMIx5oOUjqBa4DozwzuMaTjuUa_LRsQ8iX-t-ILs3tl0SRaK1x34KVU8azVW_kF1jgfYlaruifTEmDkff_-sy0)

![image](https://uml.planttext.com/plantuml/png/bLHBReCm4Dr7uWwZh8X4Bi2YIfMeKXRjWlG24pEaLi6cOuDwdovwa5oiTa8814ZRdNcUz-RDnwoCHRPLaGSpAsrEi95uO2mGKe8TVLIaX4HOmcEDkKI6X1oZObIMWbamGs4rmpgNT09A9oQ5BDqrR1t26GewKmNg_dqBhxMohFESU2AW3oTKQYDTMgad8peUknSxQImLkA4dedIFujsNq9Y7vSE8vHZSbp78hvHZYuQBO3QCzGgDM0pqAVTooFebMSda6lv6V2KfRJ42eGl7GrVpPEgHVZeRgdPJcrQBWA_DscuMlY4ZGZtz60J_KtJSQ0p-b7QbRcF7XXs3mRpkijgJeuynRhBYvRZpEk6zeZkh58EhKsPI8B_ekZFMNh4HzCsqLvCZ4bfbaWiF9oHeBtqRzLrNWpsENSSF3cJa2nGsgnR1_Ano_3v-wVD2fEYd1QRokwtdBjL0ST9krWGaJSAqiVgdz_1Cok21YlMrvh1dhsHzUcz3XojIwUa_zGC0)