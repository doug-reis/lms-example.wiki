# Introdução

# Criando um message channel

## Criando campos

# Utilizando o LMS
## Implementação em LWC

```
import { LightningElement,track } from \'lwc\';
import { publish,subscribe,unsubscribe,createMessageContext,releaseMessageContext } from \'lightning/messageService\';
import CANAL_EXEMPLO from \"@salesforce\/messageChannel\/ApresentacaoMensal__c\";

export default class ExemploMessageChannelLWC extends LightningElement {
    @track message = \'\';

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