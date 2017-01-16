### Organização dos arquivos XML gerados

```
├── .ArquivosXML/
│   ├── NFe
│   │   ├── ConsultaStatusServidorNFe                   #Consultas do status dos Webservices
│   │   │   ├── AAAA-MM-DDTHHMMSS.-ped-sta.xml          # envio
│   │   │   ├── AAAA-MM-DDTHHMMSS.-sta.xml              # resposta
│   │   ├── ConsultaCadastro                            #Consulta cadastro contribuinte
│   │   │   ├── X_Y-cons-cad.xml                        # X=CPF_ ou CNPJ_ ou IE_, Y=numero CPF/CNPJ/IE, envio
│   │   │   ├── X_Y-cad.xml                             # X=CPF_ ou CNPJ_ ou IE_, Y=numero CPF/CNPJ/IE, resposta
│   │   ├── homologacao                                 #Emitidos em ambiente de homologação. (igual ao produção)
│   │   ├── producao                                    #Emitidos em ambiente de produção.
│   │   │   ├── AAAA-MM                                 #Ano e mês da emissão
│   │   │   │   ├── NFeSituacao                         #Consulta da situação atual da NF-e na Base de Dados do Sefaz
│   │   │   │   │   ├── X-ped-sit.xml                   # X=chave de acesso NFe, envio
│   │   │   │   │   ├── X-sit.xml                       # resposta
│   │   │   │   ├── Lotes                               #Envio de lote de NFes
│   │   │   │   │   ├── X-env-lot.xml                   # X=idLote, envio
│   │   │   │   │   ├── X-rec.xml                       # resposta
│   │   │   │   │   ├── X-nfe.xml                       # X=chave nfe, NF-es do lote enviado
│   │   │   │   ├── Recibos                             #Consulta de recibos
│   │   │   │   │   ├── X-ped-rec.xml                   # X=numero do recibo, envio
│   │   │   │   │   ├── X-pro-rec.xml                   # resposta
│   │   │   │   ├── NFeAutorizada                       #Notas autorizadas
│   │   │   │   │   ├── X-pro-nfe-aut.xml               # X=chave, protocolo da nota autorizada
│   │   │   │   │   ├── X-proc-nfe.xml                  # processamento da nota autorizada, com a NFe e protocolo
│   │   │   │   ├── NFeDenegada                         #Notas denegadas
│   │   │   │   │   ├── X-pro-nfe-den.xml               # X=chave, protocolo da nota denegada
│   │   │   │   │   ├── X-proc-nfe-den.xml              # processamento da nota denegada, com a NFe e protocolo
│   │   │   │   ├── NFeRejeitada                        #Notas rejeitadas
│   │   │   │   │   ├── X-pro-nfe-rej.xml               # X=chave, protocolo da nota rejeitada
│   │   │   │   │   ├── X-proc-nfe-rej.xml              # processamento da nota rejeitada, com a NFe e protocolo
│   │   │   │   ├── NFeInutilizada                      #Solicitacoes de inutilizacao de faixas de numeros de notas
│   │   │   │   │   ├── X-ped-inu.xml                   # X=UF+ano+cnpj+modelo+serie+numero_inicial+numero_final, envio
│   │   │   │   │   ├── X-pro-inu-.xml                  # resposta, autorizado ou rejeitado (aut ou rej)
│   │   │   │   │   ├── X-inu.xml                       # resultado do processamen, caso autorizado.
│   │   │   │   ├── NFeDestinada                        #Consulta de notas destinadas para um determinado CNPJ
│   │   │   │   │   ├── *CNPJ                           #numero do CNPJ do destinatario da nota
│   │   │   │   │   │   ├── X-env-consnfedest.xml       # X=AAAAMMDDHHMMSS, envio
│   │   │   │   │   │   ├── X-consnfedest.xml           # resposta, (-rej.xml caso haja rejeição)
│   │   │   │   ├── NFeDownload                         #Notas baixadas
│   │   │   │   │   ├── *CNPJ                           #numero do CNPJ do destinatario da nota
│   │   │   │   │   │   ├── X-env-downloadnfe.xml       # X=AAAAMMDDHHMMSS, envio
│   │   │   │   │   │   ├── X-downloadnfe.xml           # resposta, (-rej.xml caso haja rejeição)
│   │   │   │   ├── DANFE                               #DANFES geradas
│   │   │   │   │   ├── X.pdf                           # X=chave, danfe em pdf
│   │   │   │   ├── DANFCE                              #DANFCES geradas
│   │   │   │   │   ├── X.pdf                           # X=chave, danfce em pdf
│   │   │   │   ├── Eventos                             #Eventos (Cancelamento, carta correção, manifestação destinatário)
│   │   │   │   │   ├── *Nome do evento                 #Cancelamento, Correcao ou Manifestacao (*can, cce, confrec)
│   │   │   │   │   │   ├── X-env-*.xml                 # X=numero do lote, envio de lote de eventos.
│   │   │   │   │   │   ├── X-rec-*.xml                 # X=numero do lote, resposta
│   │   │   │   │   │   ├── X-Y-ret-*-                  # X=chave da NF-e, Y=numero da sequencia dos eventos, retorno (rejeitado ou autorizado)
│   │   │   │   │   │   ├── X-Y-proc-*.xml              # X=chave da NF-e, Y=numero da sequencia dos eventos, processamento do evento, caso autorizado.
```