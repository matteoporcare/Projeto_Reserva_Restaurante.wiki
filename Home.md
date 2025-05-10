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

![image](https://uml.planttext.com/plantuml/png/ZLHDQ-Cm4Bq7yX-4ZmikswifeQPnsKBhX3IxzuazQGMsnkYZBBliVr_9iYFBEBGNOxrvysQUPknxfK5gqpRhrNg5mhJiLOCswe0AvGUml-iLOm-xyl7fy99lStVQ5-MsA8z57ydBX-Av3_oRAUpX3LeKchn6lZ_iVkNRdNilNe-xGpaSWbolK3MW58lAfupN6UD2-qCD6dwGX8njGUEHj-XnrPVDOWC-9D46ZGIXCNFQuy57MrHMxCK-_RaREy_OnSIykr5XiKD1BRe-91Tl7Z62rr3FG1GrIgmeHZKsU2OnuxvRmvBJen4L9p6sDsKu5zRzCrVwpddPU1W-eE5G4Ownt0D0cyYJIrasOrgKD04gwA0Qx8IXSDMHu2VU394JKHCLkDIzScKQfZN8ENIEP_UeZ0T_-fVFnZkfFsHySM3O0czYIA5uXm1Df6UhFXEtlabcxDmGwALDdUoOdwEcUcQR2wMvDjpUtZuivzC26lMrHFYYVms_uMWlKRc9NPhljSTlC_b-S_CjOMcwOSbj4dqK6Kiasd7_WHgIISPjeFVxPdbKcUuQ9pHjYMVa6bX7qfCljIu9lfrHjoEb3BVSi7S3uovDbnkky8GsOLoKcV3OOF1sdHjgHkp5UGJ3VMhakPDKeL8kzzx-BVhVz7y0)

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

| Caso de Uso          | Avaliar Restaurante             |
|----------------------|---------------------------------|
| Ator                 | Cliente                         |
| Pré-condição         | Usuário autenticado e com reserva concluída |
| Fluxo básico         | 1. Cliente acessa reserva finalizada           |
|                      | 2. Seleciona a opção de avaliação              |
|                      | 3. Envia nota e comentário                     |
|                      | 4. O sistema registra a avaliação             |
| Fluxo alternativo 1  | Reserva não encontrada ou ainda não concluída – sistema exibe erro |
| Pós-condição         | Avaliação armazenada e disponível para visualização                |

| Caso de Uso          | Realizar Reserva de Mesa        |
|----------------------|---------------------------------|
| Ator                 | Cliente                         |
| Pré-condição         | Usuário autenticado             |
| Fluxo básico         | 1. Cliente escolhe restaurante e data/horário   |
|                      | 2. Visualiza mesas disponíveis                  |
|                      | 3. Seleciona uma mesa                         |
|                      | 4. O sistema reserva a mesa e confirma         |
| Fluxo alternativo 1  | Não há mesas disponíveis – sistema exibe mensagem |
| Pós-condição         | Reserva registrada no sistema   |

| Caso de Uso          | Gerenciar Disponibilidade de Mesas |
|----------------------|------------------------------------|
| Ator                 | Restaurante                        |
| Pré-condição         | Restaurante autenticado            |
| Fluxo básico         | 1. Restaurante acessa o painel de disponibilidade de mesas |
|                      | 2. Seleciona dia/horário a ser configurado     |
|                      | 3. Adiciona ou remove mesas disponíveis        |
|                      | 4. O sistema atualiza o mapa de disponibilidade|
| Fluxo alternativo 1  | Dados inválidos ou conflito de horários – sistema exibe mensagem de erro |
| Pós-condição         | Disponibilidade atualizada no sistema          |

| Caso de Uso          | Gerenciar Unidade do Restaurante  |
|----------------------|-----------------------------------|
| Ator                 | Restaurante                       |
| Pré-condição         | Restaurante autenticado           |
| Fluxo básico         | 1. Restaurante acessa o menu de unidades            |
|                      | 2. Edita informações da unidade (endereço, nome, status) |
|                      | 3. Salva alterações                            |
|                      | 4. O sistema atualiza as informações no banco de dados |
| Fluxo alternativo 1  | Dados inválidos ou unidade inexistente – sistema exibe mensagem de erro |
| Pós-condição         | Unidade atualizada com sucesso    |

| Caso de Uso          | Gerenciar Plataforma             |
|----------------------|----------------------------------|
| Ator                 | Administrador (ADM)              |
| Pré-condição         | Administrador autenticado        |
| Fluxo básico         | 1. ADM acessa o painel de administração         |
|                      | 2. Visualiza lista de usuários e restaurantes   |
|                      | 3. Ativa, desativa, edita ou exclui contas      |
|                      | 4. Visualiza relatórios de reservas e avaliações|
| Fluxo alternativo 1  | Falha de conexão ou permissão negada – sistema exibe mensagem de erro |
| Pós-condição         | Plataforma gerenciada com alterações persistidas|


![image](https://uml.planttext.com/plantuml/png/VP9DQiCm48Nt1jzXeBj2Bj15IKX3AJHG35sLBYRI90oHHqQolEXrkkYgf_35AjbfRDUcMkddlVVDI5hx6bqTIfDd_inIeSCI3gZE9sU3wAqrri7DiHjvbcS0RxVli5hTmouwjTqQ9ga9xk3PdbZWiax2gI1P2aB37oZQ5kJ9DHXjJyAAqO7hTv9nBblY_PufAyg4zbjZNzySksbYNegBhdxUuMeC3Y-r3f8bL7_QVhMV5aWQnfurlurYI4qsHTv7bcPVMU436zQeHtSpbgUGHt8aggjZJnxzkA5_jA_IvKRYJdDyJWXo1It85ijDg6alcuVzzLNZFC-6xJ_y5uCr7gqhSTHqXImKVzMoRe99x3M9xdxX3m00)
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

---

## Modelos de Interação
### Diagrama de Sequência: Realiza Reserva Mesa
![image](https://uml.planttext.com/plantuml/png/TPB1JiCm38RlbVeErav5WXVO0MtgE2AXZHSmZM6MqgGuteHuUjmsj6ChfwRnvp-__sIJ54LFhIyBPVK4EyOFmHR14HpeyqIXOOGzeUTlb3qbaZC-KyAoA0jiD0hKdYaebKLdKjnmXq5XzKeUB_0LO89-xmhBI1s3IlIUP03dtsLyWFBwXkXYOlF5yIyyRVVEisTuU1nCmHgs3QM4Sc6xkYkBeMZGBx-6foz-usjiIV15oC8xakpGnRIaEGrfz25w6q6dY2lNTutICsTTkMujjV0j_X-yTIOV0ygE5FsHKjNQhTo3GyN5KwQuUdFep_DH-RlGbISV8xBIEqkB3SOneWq5Dxoq7m00)
### Diagrama de Sequência: Gerenciar Disponibilidade De Mesas
![image](https://uml.planttext.com/plantuml/png/ZL9BJiCm4DrRyXsyJ2LwWInG-LIm0Q662mpE09OSEupj2d4ahi756ATfyo4Wf2picVURSJOX0iNKM2cYYHRLjO4NWWPKZQh2j_JrwRI1KjqWOJuH8qBhdNaorjJ0AFxkC42GGWhGqPFQ8Qic0XTHYfRrZJOjtzGZMkYnut8kNNaNoLkBzBCthUomzS6mZ_67fXGZGxK-7snKgIuqXW1qZD-WYnqj52if1Y2pnYAbshxpX7G2PFJVFZ61DHz0i_KKBZL8dUMPUlK477lkF9sVnIflULf-cQEg1l-Ba1GpTZV9P4CiU9c21igN1q_tdT18RvKdcrBMIx5oOUjqBa4DozwzuMaTjuUa_LRsQ8iX-t-ILs3tl0SRaK1x34KVU8azVW_kF1jgfYlaruifTEmDkff_-sy0)
### Diagrama de Sequência: Avaliar Restaurante
![image](https://uml.planttext.com/plantuml/png/dLD1ReD03BmZyGSVKobyW4ELAkaXbnwQVi1TJ6jfsQLcGVrF3vNw3JvMar8215IfDsDxPZpsigi2IgWB6qTeWXVOMoONA8xYgDGA6oxH1JXgJd8qTDUWPJJef_KXlVSkYBUMPALXcdwaqbUimknNEtJ4Mh0VAd2m10V65y428ICuqLlTVZd324al8tDKxmgIsmKdAUXNLQ4yaSKXkxc9e-lUZg4dIu7U-PclKN_AbKBap2l91UPym2qONoWETHchuWkBra5SewRNsROWbtqS3qg-G3DXJy78VobdH5sKZQdclKjl88KARJD63P72bn2GJ6NnDpnrH3ztMN4zUYmfg57EsU23RqPddPZTmdYOLTgbqsj7pbAWtEl9_A4ljP_jXz-eGgYhC-EEN7R-ARy1)
### Diagrama de Sequência: Gerenciar Unidade do Restaurante
![image](https://uml.planttext.com/plantuml/png/bLD1JiCm4Bn7oX_sMAJa0nnG4GNKAuK7BCu6LdAyOUrKY2Vn3Jx6fXIQG8hIcptspipEsikOK5FN-3nBd3p1Yl59iK6e23Rqqdsy1yS89ToIKhzKU0XSeHrN0dTazPrYI9Hdw9Be66gDd1stjZj-i3P4QtGqf_HAGbBndlJtbLOYcm6M4KsU3RPGNaogmJaO42FgFNdywNJVwE8ipoQhZ6rCGg_yo7eZsdGUpSbrnGwbhvzherKoxMVI5LOIlmq4QQW02fKvSr90zuKNaCXJBO7cEJnartiDMslnP9bH8mF2dTBK2FfiKuUUtr3NeRPiq0d5MMAdIqNqMzG1jXYiTuoJXUK_GUa1tnZxtt6EhHqPh9DGi_Mkb_imzWzZQGdiljyd)
### Diagrama de Sequência: Gerenciar Plataforma
![image](https://uml.planttext.com/plantuml/png/dPDHIiGm48RV0xb37hVWNi07sM91V11armkCwLG6qgHEqaKyajVmOawxAstMhgo-XSa_t__pXsnY0avzwxHAb1oQYk25eGLJezdXQ__vuIs1MPixP1oER1uT96W2jw2LLc1JO5FMBNcAYQ4Eh5KdKBBKWK_ctYVa1YoMrKD-Cu5kWqySdCEJtIrs8P8OKDYYHErPfZZOPePcVPFPc6iZXnY1dz3194sqXrMXLQQLtQKWmeZ1IH0fg1AJk1C4jkE-LeiRGbeEB2n7GzEpMHn0P-Jhyvb6pXppMvgJJl2DdYdFy0DNN5Hkwi7H-x6O5K_xbvUBVazG7a4sI9PwW5sPdFQFgh_JpQO7Tl77faJIa4WjXCEhRz3Nur_v0W00)

## Diagrama de Classes de Projeto
![image](https://uml.planttext.com/plantuml/png/ZLRTQzim47ylz7yGUVAsfAolfeI69cM1DWbfjlUBVMa5jcGaEPID_U_JXsLBZihw4gpx_DtlJgVSImL2jNLrVNLzXQojoOi2rSezIXHd87-khmXvs6uUr_ldnN9XJhlLPhdQ75PMizWyh9wiukyemWvUeKQck8knsEstlnRBhVbUlHos-qrt6CBP24K5Kf8e_OpGCYUKANSeGS4FBY0dIr1ue3KwkRHfyxW0fnAebQq0fZ0tiVt1QMkKEjYp_dNdnYFFIL-4WKR8Dr9mTgAY1f5zoScPqx8J0okmkfHMHQkb1wwWCgfJnK4v7MKdhkC4O3BX8AzTiLEBgplqOMEEl6kI9yPhD6m8obwTf6MqX78aH5QYm8B7KeKLdZWRsRvfsWNbZoqhA6UUfD32ODOzUA9ItHb6vquCPwWe51ozRk44mEUUMIYf3IgCMpRq969KOCtFE9YCwR61AeK2t1IC3QUafBBXZ1vfrN5nvBoA_FbH-ozwmAPl5v23DfWKQVxR6WKF10KqK7HPXsbEuOaIz7a_wBA2C0StJJ5D6hLUjaxuqttyxruuAh2aEjP37pEx39-WNcmqfgm75bdWkovLw5HjpGsp7cDGRuVmapEDDT0g5abaRp28EcYMnV2wXRL8QpiD2Uad9bs8dYuTy3U8lZqP-A_UDHKkbJQTeX0KHBV7_7B8_MfCWnbPXq3ItW7leuKzObxNnaMmmSRxDjYKRWyeNevca3Afg6gfPcWthDXrGkgRrWXUe9GWUatMB-VXwhiROwTBAYxq2hcmcaRuKzMdO7no11Mymq4tMPhUznIDdW1jauqm1A-1cPmoB3FcBoxINg6rUp_yXehkaNyz9zzlRhvEo6ms9vFRIVHWv6GYqCvC2PF0utOmjujDs_6YRJwo6QZIXYVKsu8qN3ZZFbVluE3uk0sNigNQTbXmdSNTR9O6NE0HjOFV4AF07k1GsyUsGyx8EZa5Gy7MDQhPJwZslTSlgVqZzGy0)

## Diagrama de componentes

![diagramaComponentes](https://github.com/user-attachments/assets/95794632-7fcb-45fe-a1f0-455eea02df86)
)

## Especificação de Táticas e Padrões de Projeto e Arquitetura

### Padrões Arquiteturais
**Arquitetura em Camadas (Layered Architecture)**: O sistema será estruturado com a arquitetura em camadas, promovendo separação de responsabilidades e maior coesão interna. As principais camadas são:

**Camada de Apresentação**: Interface gráfica para clientes, restaurantes e administradores, oferecendo funcionalidades como reservas e gerenciamento de mesas.

**Camada de Aplicação**: Contém as regras de negócio relacionadas a reservas, disponibilidade de mesas, notificações e gerenciamento de perfis de usuários.

**Camada de Persistência**: Intermedia o acesso ao banco de dados, encapsulando a lógica de armazenamento e recuperação de informações.

**Camada de Banco de Dados**: Responsável pelo armazenamento persistente de informações como dados de clientes, restaurantes, reservas.

### Padrões de Projeto

**MVC (Model-View-Controller)**
Utilizado na construção do frontend, separando os dados (Model), a visualização (View) e a lógica de controle (Controller), facilitando a manutenção e evolução da interface do usuário.

**Observer**
Adotado para o sistema de notificações de reserva. Quando uma reserva é confirmada, o restaurante e o cliente são notificados automaticamente, permitindo comunicação assíncrona e desacoplada.

**Strategy**
Aplicado na lógica de alocação de mesas, permitindo a escolha e modificação dinâmica de estratégias (ex.: prioridade por número de pessoas, preferência por janela, mesas próximas etc.).

**Singleton**
Utilizado para componentes que devem ter apenas uma instância ao longo do sistema, como o serviço de autenticação e o sistema de gerenciamento de notificações.

**Repository**
Abstrai a camada de persistência de dados, fornecendo uma interface coesa para o acesso aos dados do sistema e facilitando a substituição ou simulação do banco de dados em testes.

### Táticas de Qualidade

**Usabilidade**

Interfaces intuitivas com navegação simplificada e feedback visual consistente.
Exibição clara do status das reservas e histórico de uso para clientes e restaurantes.

**Escalabilidade**

Backend modularizado e preparado para escalabilidade horizontal.
Comunicação entre cliente e servidor via APIs RESTful ou GraphQL.

**Desempenho**

Uso de cache para reservas frequentes e dados de usuários.
Consultas otimizadas e indexação no banco de dados para acesso rápido.

**Segurança**

Autenticação com tokens JWT e controle de acesso por perfil.
Criptografia de dados sensíveis e validação de entrada para evitar ataques.

**Manutenibilidade**

Código modular, bem documentado e com versionamento.
Adoção de testes automatizados e princípios SOLID para facilitar refatorações.

