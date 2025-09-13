# Stakeholders
1. Contratante: Utilizar o App para solicitar manutenção do veículo;
2. Acionistas: Lucro dos serviços prestados;
3. Prestadores de Serviço: Venda do serviço e alcance ampliado para seu negócio.

# Requisitos Funcionais (RF)
* **RF1:** O aplicativo deve conter e permitir um sistema de cadastro de contratantes e prestadores de serviço;
* **RF2:** O sistema deverá localizar prestadores próximos da região solicitada, por meio de geolocalização;
* **RF3:** O contratante poderá solicitar diferentes tipos de serviços, como: guincho, troca de pneu/bateria, diagnóstico (revisão geral), etc;
* **RF4:** O sistema apresentará uma estimativa de tempo e preço antes da confirmação do serviço;
* **RF5:** O sistema disponibilizará meios de pagamentos (cartão, Pix, dinheiro, etc.)
* **RF6:** O sistema deve notificar o prestador sobre novas solicitações de serviço, assim como o prestador poderá aceitar ou recusar chamadas em tempo real;
* **RF7:** O sistema deve manter o histórico geral, seja ele de pagamento e dia/hora do serviço realizado;
* **RF8:** O usuário deverá efetuar login, para acessar o sistema.

# Requisitos Não Funcionais (RNF)
* **RNF1 - Usabilidade:** O aplicativo deve exibir instruções claras e ícones intuitivos em todas as telas para que o usuário compreenda as funções sem necessidade de suporte externo;
* **RNF2 - Desempenho:** O sistema deverá processar solicitações de chamadas de serviços em até 2 segundos após a confirmação do contratante;
* **RNF3 - Confiabilidade:** O sistema deve registrar logs de falha;
* **RNF4 - Segurança:** O sistema bloqueará automaticamente usuários após 5 tentativas de login;
* **RNF5 - Compatibilidade:** Será integrado APIs de mapas e formas de pagamento;
* **RNF6 - Manutenibilidade:** O código deve seguir boas práticas, como: documentação, endentação. Para facilitar manutenção e alteração.

# Restrições Técnicas
* **RT1 - Linguagem de programação:** O aplicativo será desenvolvido em React Native, para suportar sistema Android e iOS;
* **RT2 - Banco de Dados:** Poderá ser utilizado o FireBase ou PostgreSQL;
* **RT3 - Geolocalização:** Será utilizado Google Maps API, para localização e rotas.

# Regras de Negócio
* **RN1:** O prestador só receberá a solicitação se aceitar dentro de um prazo de 60 segundos;
* **RN2:** O valor de serviço será definido de ardo com a distância e tipo de atendimento;
* **RN3:** O pagamento será processado via app e repassado ao prestador, descontada a taxa da plataforma;
* **RN4:** Cancelamentos pelo motorista podem gerar taxas, dependendo do tempo após a chamada;
* **RN5:** Somente prestadores cadastrados e verificados poderão atender chamados.

# Diagrama
<img width="758" height="921" alt="Diagrama sem nome drawio_atualizado" src="https://github.com/user-attachments/assets/69538d07-5e06-4a67-9b31-3a17163bd5aa" />
