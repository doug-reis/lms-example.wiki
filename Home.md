# Introdução

# Criando um message channel

## Criando campos

# Utilizando o LMS
## Implementação em LWC

```
import { LightningElement,track } from 'lwc';
import { publish,subscribe,unsubscribe,createMessageContext,releaseMessageContext } from 'lightning/messageService';
import CANAL_EXEMPLO from "@salesforce/messageChannel/ApresentacaoMensal__c";

export default class ExemploMessageChannelLWC extends LightningElement {
    @track message = '';

    subscription = null;

    // Metodo para criação do contexto de tela - vinculando a Sessão do Cliente
    context = createMessageContext();

    connectedCallback() {
        this.subscribeMC();
    }

    publishMC() {
        // Objeto com os campos do Message Channel
        const message = {
            myMessage: this.message,
            sourceSystem: "ExemploMessageChannelLWC"
        };

        // Metodo de publish padrão do Lightning Message Service
        publish(this.context, CANAL_EXEMPLO, message);
    }

    subscribeMC() {

        if (this.subscription) {
            return;
        }

        // Metodo subscribe ouve mensagens enviadas para um contexto especifico de um canal especifico
        this.subscription = subscribe(this.context, CANAL_EXEMPLO, (message) => {
            console.log('Esse é a nossa mensagem: ', message);
        });
    }
 
    unsubscribeMC() {
        // encerrar o processo de escuta do canal
        unsubscribe(this.subscription);
        this.subscription = null;
    }

    disconnectedCallback() {
        // retirar o contexto atual
        releaseMessageContext(this.context);
    }

}
```


## Implementação em Visualforce
```
<apex:page>
  
    <div>
        <p>Enter Your Message Here:</p>
        <input type="text" id="theMessage" />
        <button onclick="publishMC()"> Publish Msg</button>
        <br/><br/>
            <button onclick="subscribeMC()">Subscribe</button>
            <button onclick="unsubscribeMC()">Unsubscribe</button>
        <br/>
        <br/>
        <p>Received message:</p>
        <label id="MCMessageText"/>
    </div>
  
    <script>
        
        // Definição do Message Channel
        var CANAL_EXEMPLO = "{!$MessageChannel.ApresentacaoMensal__c}";
        var subscriptionToMC;

        function publishMC() {
            // Objeto com os campos do Message Channel
            const message = {
                myMessage: document.getElementById('theMessage').value,
                sourceSystem: "ExemploVisualforcePage"
            };

            // Metodo de publish padrão do Lightning Message Service
            sforce.one.publish(CANAL_EXEMPLO, message);
        }

        function displayMessage(message) {
            var textLabel = document.querySelector("#MCMessageText");
            textLabel.innerHTML = message ? JSON.stringify(message, null, '\t') : 'no message payload';
        }

        function subscribeMC() {
            if (!subscriptionToMC) {
                // Metodo subscribe ouve mensagens enviadas para um canal especifico
                // e chama o metodo definido no segundo parametro
                subscriptionToMC = sforce.one.subscribe(CANAL_EXEMPLO, displayMessage);
            }
        }

        function unsubscribeMC() {
            if (subscriptionToMC) {
                // encerrar o processo de escuta do canal
                sforce.one.unsubscribe(subscriptionToMC);
                subscriptionToMC = null;
            }
        }

    </script>

</apex:page>
```