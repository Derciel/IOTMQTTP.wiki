o projeto se inicia com a criação de um projeto novo na wokwi, use o emulador de ESP32

- copie o repositorio com os dados necessarios para o uso da ferramenta;
- vá para o cliente MQTT para atualizar as configuraçoes do client_MQTT;
- pegue os topicos para utilização das mensagens que seram encaminhadas para o CLIENTE MQTT e cole nas respectivas sessões; 
- Inicie o projeto no play e logo em seguida já ira aparecer as informaçoes de umidade e temperatura (tem que estar com as informaçoes de topico);
- para ativar a luz usamos o comando LIGA na parte de PUBLISH do MQTT ;
- verificar se todos os dados estão corretos.

Criação de Dashboard

vai na ferramenta de flowfuse e procure nos ... a opçao de dashboard, ela não vem ativa por padrao
- ira ter uma barra de instancias do lado direito, escolha a opção MQTT IN e crie 2 deles.
- coloque todas as configurações do mqtt que precisamos para configurar o mqtt no MQTT IN.
- pegue tambem a instancia GAUGE que vai apresentar as medidas que seram transmitidas pelo mqtt (AMBOS OS TOPICOS TEM QUE ESTAR CONFIGURADO CORRETAMENTE  UMIDADE E TEMPERATURA).
- por fim clique em baixo dos ... vai ter um triangulo para baixo e irá aparecer a opção de dashboard.

Se divirta !!

