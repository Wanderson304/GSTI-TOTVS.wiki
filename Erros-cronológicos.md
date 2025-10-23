**Erros cronológicos**

[Ao uniciar o App server somos notificados que a posta já está sendo usada](http://helpfacil.com/forum/display_topic_threads.asp?ForumID=1&TopicID=30443&PagePosition=2) <br>
[Como verificar porta de rede aberta no Windows](https://ajuda.locaweb.com.br/wiki/como-verificar-porta-de-rede-aberta-no-windows/) <br>

Abra o Prompt de comando em modo administrador e execute o seguinte comando **net stat -a**. Serão exibida 
todas as portas que estão rodando. Verifique qual está livre e adicione ao aquivo **appserver.txt**                        na linha Port= 'coloque a porta livre aqui'

Você pode criar ma regra no **Firewall** do Windows para que o **Appserver** sempre use uma porta especifica para 
se comunicar com o banco. 

Após escolher o modulo e tentar logar Erro: <br>
TOPConnect - Falha de conexão <br>

**Erro** -35([Tipo do banco];[Nme da conexão];Wanderson) <br>

**Exe:** Erro -35(MSSQL;PROTHEUS_12;[Nome do Servior]) <br>

**Solução:** 
- Verificar se o serviço Agente do banco está rodando <br>
- Verifique se o banco está  rodando <br>
- Verificar se TOPALIAS está correto no aqrquivo AppServer <br>

**Erro:** Rebuild - Ctree Error 12 - IO Error: 5 - Could not open file:  [Base](https://tdn.totvs.com.br/display/public/TAF/TAF0006_Memo_Field_value_greater_than_65535)<br>

**Exe:** THREAD ERROR (LAB-01, WANDERSON)   13/04/2020 05:25:39
c:\totvs\ambientes\p12\padrao\protheus_data\system\totvsp02.dtc: Rebuild - Ctree Error 12 - IO Error: 5 - Could not open file: not found or locked  File: c:\totvs\ambientes\p12\padrao\protheus_data\system\totvsp02.dtc on MSOPENDBF(APLIB070.PRW) 19/12/2014 17:10:32 line : 59 <br>

**Solução:** 
- Apague o arquivo **sc657370.dtc** 
- Acesse o caminho> "[UNIDADE]:\protheus10\protheus_data\system\" e remova o arquivo "sc657370.dtc" <br>
- Saia do Appserver em modo console <br>
- Apaga os **cdx** e os **idx** da pasta system. Remova a pasta **ctreeint** que fica dentro do **system** e os arquivos .FCS que estão na pasta do ctree. <br>
- Atualizar o RPO. <br>

[Falha de conexão com o banco de dados](https://www.youtube.com/watch?v=p-6MjuG8DHA) - [[TOP]] <br>

**Erro** - [WARNING: Environment MSSQL/PROTHEUS_2410 is not using the recommended collation](https://www.linkedin.com/feed/update/urn:li:activity:7363557011864567808/) <br>

**Erro** - [COMPILEERROR-300, falha no acesso exclusivo para compilar ou rodar UPDDISTR? Como resolver](https://www.youtube.com/watch?v=FmY5lZRG6q0) <br> 

**Erro:** "O tipo do ambiente encontrado está inválido" no Protheus indica que o tipo de ambiente (produção, desenvolvimento, etc.) não foi definido corretamente ou está incorreto no módulo Configurador (SIGACFG). Para resolver"

Solução:

- Acesse o Configurador: No sistema Protheus, entre no módulo Configurador (SIGACFG).
- Localize a definição do ambiente: Dentro do Configurador, procure a opção para definir o tipo de ambiente.
- Selecione o tipo de ambiente correto: Escolha o tipo de ambiente adequado para o seu caso, como "Produção", "Homologação" ou "Desenvolvimento".
- Salve as alterações: Confirme e salve a configuração para aplicar a mudança.

[[Erro:]] [EYZ010: SetOrder - Index not found. on H_EICPO151(EICPO151.APH)](https://centraldeatendimento.totvs.com/hc/pt-br/articles/10082516030231-Cross-Segmento-TOTVS-Backoffice-Linha-Protheus-SIGAEIC-Como-corrigir-o-erro-EYZ010-SetOrder-Index-not-found-on-H-EICPO151-EICPO151-APH) <br>