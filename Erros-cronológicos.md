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