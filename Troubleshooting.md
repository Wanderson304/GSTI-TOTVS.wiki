**Troubleshooting**

Associado a [Erros cronológicos](https://github.com/Wanderson304/GSTI-TOTVS/wiki/Erros-cronol%C3%B3gicos) <br>
Associado a [Performance](https://github.com/Wanderson304/GSTI-TOTVS/wiki/8.0-Performance) <br>
Associado a [Monitoramento](https://github.com/Wanderson304/GSTI-TOTVS/wiki/9.4-Monitoramento) <br>
Assocoado a [LogServer](https://github.com/Wanderson304/GSTI-TOTVS/wiki/LogServer) <br>

[Doc LogProfiler - Como executar](https://tdn.totvs.com/display/framework/LogProfiler+-+Como+executar) - [[BASE]] <br>

[Como abrir a Central de Diagnóstico](https://centraldeatendimento.totvs.com/hc/pt-br/articles/360024518391-Cross-Segmentos-Linha-Protheus-Como-gerar-arquivo-com-a-data-de-todos-os-fontes-do-RPO) <br>
[Base de Conhecimento I](https://help.totvs.com/?productLine=PROTHEUS&idSegment=5&version=12_1_221&module=Configurador&codModule=SIGACFG&country=BRA&lang=pt&serie=T) <br>
[Base de Conhecimento II](https://totvscst.zendesk.com/hc/pt-br/categories/115002257328-Documenta%C3%A7%C3%B5es) <br>
[Central de Diagnóstico - Protheus](https://tdn.totvs.com/pages/viewpage.action?pageId=776533163) <br>
[Doc TOTVS | Log Management](https://tdn.totvs.com/display/tec/Log+Management) <br>
[Como gerar o LogProfiler e Dbtrace no Protheus](https://centraldeatendimento.totvs.com/hc/pt-br/articles/360019902592-Cross-Segmento-Backoffice-Linha-Protheus-SIGAEST-Como-gerar-o-LogProfiler-e-Dbtrace) <br>
[Como Habilitar LogProfiler - parte 1](https://centraldeatendimento.totvs.com/hc/pt-br/articles/1500003512722-MP-FIS-Como-Habilitar-LogProfiler)  - [[TOP]] <br>
[Como Habilitar LogProfiler - parte 2](https://tdn.totvs.com/pages/releaseview.action?pageId=286741031) [[TOP]] <br>
[Como Habilitar LogProfiler - parte 3](https://tdn.totvs.com/display/public/framework/LogProfiler+-+Como+executar) <br>
[Dentificando e corrigindo alguns erros causados ao abrir o programa inicial no SmartClient](https://terminaldeinformacao.com/2024/12/11/identificando-e-corrigindo-alguns-erros-causados-ao-abrir-o-programa-inicial-no-smartclient/) - [[BASE]] <br>

[Explorando as Configurações do NetTest no TOTVS | SmartClient e Application Server](https://www.bmtecbrasil.com.br/explorando-as-configuracoes-do-nettest-no-totvs-smartclient-e-application-server/) <br>
[Novidade 2310: Central de Diagnóstico Protheus](https://www.youtube.com/watch?v=YGIBvQdEZ1I) <br>
[Central de Diagnóstico Protheus: Versão antiga](https://www.udemy.com/course/protheus-12-arquitetura-e-instalacao-na-pratica/learn/lecture/29787066#overview) <br>
[Central de Diagnóstico Protheus: desvendando suas funcionalidades avançadas](https://www.bmtecbrasil.com.br/a-central-de-diagnostico-protheus-desvendando-suas-funcionalidades-avancadas/) <br>
[LOGs no Totvs Protheus Embedded Audit Trail](https://www.youtube.com/watch?v=RjhzKlZvn1M&list=PL4oHrOPCBYzbTxR0WIEth-aNURpRbv6pI&index=5) - [[Muito Importante]] <br>
[Como realizar a análise do trace](https://centraldeatendimento.totvs.com/hc/pt-br/articles/360029088632--Cross-Segmentos-Linha-Protheus-Como-realizar-a-an%C3%A1lise-do-trace) <br>

**TOTVS - TDS Replay**

[TOTVS - TDS Replay 2.0](https://www.youtube.com/watch?v=iU2UOtQ6GGI) - [[TOP]] <br>
[Linha Protheus - Como gerar o TOTVS Replay](https://centraldeatendimento.totvs.com/hc/pt-br/articles/12043028898199--Cross-Segmentos-Linha-Protheus-Como-gerar-o-TOTVS-Replay) <br>
[OTVS - TDS Replay - Avançado](https://hotmart.com/pt-BR/club/tipremium/products/360498/content/k7QN9Y2xOy?access_source=hub_home_product_card) <br>

**Erros do dia a dia**

- [Códigos de erros do TOTVS SmartClient – Microsiga Protheus](https://www.2fconsultoria.com.br/2017/09/conhea-os-cdigos-de-erros-totvs-smartclient-microsiga-protheus/#google_vignette) <br>
- [ERR0002: Não foi possível estabelecer conexão com TOTVS Application Server. Verifique suas configurações (rede ou TOTVS SmartClient ou contate o administrador do sistema.](https://centraldeatendimento.totvs.com/hc/pt-br/articles/360028339672-Framework-Linha-Protheus-ERRO-002-Conex%C3%A3o) <br>
[[Solução que funcionou]] Iniciar o Liceserver, iniciar o appserver.exe na pasta C:\TOTVS\Protheus\Protheus\bin\appserver depois iniciar o serviço services <br>

**Outros**

[Estrutura do Error.log](https://unit.edusense.app/#/player/228?lesson_id=1943) <br>

Para abrir a Central de Diagnóstico no Protheus <br>
_pressione a combinação de teclas Shift + F6_

Local do log de erro e instalação do Protheus <br>
_protheus\protheus_data\system\error.log_

Log de erro do DBAccess <br>
_TOTVSDBAccess\windows\dbaccess_

Consolelog=1: Ativa a gravação do log de console. <br>
LogProfiler=1: Habilita o LogProfiler para rastreamento detalhado (na seção do ambiente). <br>
ConsoleFile=C:\Caminho\console.log: (Opcional) Define um caminho e nome de arquivo diferente para o log. <br>
