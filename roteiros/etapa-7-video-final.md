## 21. Roteiro do vídeo final

### 21.1 Ficha técnica

| Item | Valor |
| ---- | ----- |
| Endereço | https://www.youtube.com/watch?v=bVAY5JtyTDI |
| Duração | 11 min 33 s |
| Formato | gravação de tela com narração, 1280x720 |
| Apresentadores | os cinco integrantes do grupo |
| Material mostrado | os arquivos deste repositório e o repositório do sistema, abertos no navegador |

O vídeo percorre as sete etapas na mesma ordem em que elas foram produzidas. Cada integrante apresenta um trecho, e a passagem de um trecho para o outro acompanha a passagem de uma etapa para a seguinte, de modo que a evolução do trabalho apareça como uma sequência e não como sete assuntos separados.

### 21.2 Divisão da apresentação

| Bloco | Início | Integrante | Assunto | Arquivo mostrado na tela |
| ----- | ------ | ---------- | ------- | ------------------------ |
| 1 | 00:00 | Lucas | Sistema, usuários e fluxo | `README.md`, `docs/etapa-1-usuarios-ativos-e-pontos-de-interacao.md`, `docs/etapa-1-visao-geral-do-fluxo.md` |
| 2 | 00:58 | Cristhian | Ameaças STRIDE e casos de abuso | `docs/etapa-1-ameacas-stride-e-casos-de-abuso.md` |
| 3 | 02:45 | Beatriz | Análise, priorização e tratamento de riscos | `docs/etapa-2-analise-e-priorizacao-de-riscos.md`, `docs/etapa-2-tratamento-dos-riscos-nist.md` |
| 4 | 04:04 | Rafael | Requisitos, vulnerabilidades catalogadas e arquitetura | `docs/etapa-3-requisitos-e-vulnerabilidades.md`, `docs/etapa-3-arquitetura-segura.md` |
| 5 | 06:13 | Luis | Código seguro e verificação com o ZAP | `docs/etapa-4-codigo-seguro.md`, `docs/etapa-5-verificacao-vulnerabilidades.md` |
| 6 | 07:54 | Lucas | Detecção de intrusões e resposta a incidentes | `roteiros/etapa-6-deteccao-de-intrusoes.md` |
| 7 | 09:01 | Cristhian | Pipeline DevSecOps e o sistema implementado | `roteiros/etapa-7-devsecops.md` e o repositório `comer-tche` |

### 21.3 Roteiro bloco a bloco

#### Bloco 1, a partir de 00:00, o sistema

Abre no `README.md` do repositório, apresentando o Comer-Tchê! como uma plataforma de delivery de comida com quatro tipos de usuário. Mostra o índice das seções, a identificação do sistema, os integrantes, a descrição e a seção que delimita o que o sistema **não** faz.

Passa para os quatro perfis de acesso, cliente, restaurante, entregador e administrador, e em seguida para a visão geral do fluxo. No diagrama, aponta os quatro usuários conectados por um aplicativo, o aplicativo falando com o gateway de pagamento e com a API de mapas, e, dentro do próprio sistema, o banco de dados e o registro de logs.

#### Bloco 2, a partir de 00:58, ameaças e casos de abuso

Apresenta o STRIDE como uma lista de seis tipos de ameaça e faz a distinção que orienta toda a etapa: o STRIDE classifica a ameaça, não a técnica de ataque.

Mostra as onze ameaças mapeadas e para em uma delas, a **T09**, elevação de privilégio no painel administrativo, em que um cliente comum chama diretamente a API administrativa porque a permissão é verificada apenas escondendo o botão da tela. Anuncia que essa ameaça vai reaparecer no resto da apresentação, o que de fato acontece nos blocos 4, 5, 6 e 7.

Detalha o caso de abuso **CA01**, pedido fraudulento com conta sequestrada, na sequência em que ele ocorre: o atacante testa senhas vazadas de outros serviços, uma delas funciona, ele entra na conta, troca o endereço de entrega para um endereço próprio e fecha um pedido com o cartão já salvo. Mostra que o caso realiza quatro categorias do STRIDE ao mesmo tempo, Spoofing, Tampering, Repudiation e Information Disclosure, e exibe a tabela de cobertura dos cinco casos de abuso.

Fecha nas considerações finais: ameaças mais preocupantes, ativos mais importantes, abusos de maior impacto, dificuldades encontradas e as possíveis medidas de proteção.

#### Bloco 3, a partir de 02:45, riscos

Explica o objetivo da etapa, transformar as ameaças em riscos que possam ser comparados e priorizados, e o método: probabilidade e impacto avaliados separadamente e multiplicados para chegar a uma pontuação.

Apresenta o resultado, onze riscos no total, sendo seis críticos, três altos e dois médios, e destaca o risco de maior pontuação, a indisponibilidade do sistema no horário de pico. Justifica a posição dele pelo alcance: atinge clientes, restaurantes e entregadores ao mesmo tempo.

Passa ao tratamento com o NIST CSF 2.0, apresentando as seis funções e as quatro estratégias possíveis, evitar, reduzir, compartilhar e aceitar. Mostra que reduzir foi a estratégia aplicada em dez dos onze riscos e explica o que ela significa na prática, implementar medidas que diminuam a probabilidade ou o impacto.

#### Bloco 4, a partir de 04:04, requisitos e arquitetura

Mostra a tabela 11.1 e o requisito **RS01**, usando-o para defender o critério de verificação: se um cliente tentar chamar a API administrativa, o sistema precisa devolver 403 e registrar o evento na auditoria. Observa que um requisito sem critério objetivo não serve para a engenharia, e que é justamente esse código HTTP que vira teste automatizado na etapa seguinte.

Passa à tabela 11.2, das vulnerabilidades catalogadas, explicando por que associar cada ameaça a um catálogo reconhecido como o CWE e o OWASP Top 10: tira o problema da abstração e dá acesso a correções já documentadas pela indústria. Usa o IDOR e o CWE-639 como exemplo.

Percorre o diagrama da arquitetura na ordem do fluxo: a borda perimetral com o WAF e o API Gateway filtrando volume e tráfego malicioso, o guarda de autorização interceptando a requisição antes de qualquer código de negócio rodar e validando permissão e posse do recurso, e só então o banco de dados e o registro de auditoria.

Termina na **Decisão 1**, que sustenta o projeto: esconder o botão na interface não é segurança, porque a API pode ser chamada diretamente. A regra é negar por padrão, *default deny*. Emenda dizendo que essa decisão é a especificação de código e de teste da etapa seguinte.

#### Bloco 5, a partir de 06:13, código seguro e verificação

Explica a escolha de duas práticas ligadas aos riscos mais críticos e destaca a ordem de trabalho: os testes de segurança foram escritos **antes** do pseudocódigo, justamente para não escrever testes que apenas confirmam o que já foi feito.

Apresenta a Prática 1, controle de autorização com verificação de propriedade, e a Prática 2, validação de entrada, indicando que ambas seguem referências do OWASP.

Passa à etapa 5. Explica que, como o Comer-Tchê! não estava totalmente implementado no momento da verificação, a varredura foi feita contra uma aplicação deliberadamente vulnerável, rodando isolada na máquina local. A ferramenta foi o OWASP ZAP em modo *baseline*, uma varredura passiva que não ataca a aplicação. O resultado: 65 endereços percorridos, nenhum alerta alto, dois médios e cinco baixos.

Analisa os três principais achados, a falta de cabeçalhos de segurança, uma configuração de CORS aberta demais e uma função do Angular que desativa a proteção contra XSS, ligando cada um a uma categoria real do OWASP.

Fecha com a interpretação que dá sentido à etapa: o mais importante foi **o que a ferramenta não viu**. Os riscos críticos do projeto, como o IDOR, dependem de entender a regra de negócio, e por isso não aparecem em uma varredura automática.

#### Bloco 6, a partir de 07:54, detecção de intrusões

Apresenta o conceito e a diferença entre prevenir e detectar. Mostra a seção 19.3, com as quatro categorias de evento que o sistema registra: autenticação e sessão, controle de acesso e autorização, validação de entrada e exceções da aplicação, e modificações críticas de dados e de sistema.

Passa às três regras de detecção definidas para o contexto do sistema, apresentando para cada uma o risco observado, a fonte de dados, a condição de alerta e a resposta inicial.

Termina no fluxo de resposta a incidentes, em quatro fases: triagem e validação, contenção imediata, erradicação e correção, e recuperação com pós-análise.

#### Bloco 7, a partir de 09:01, DevSecOps e o sistema implementado

Define o pipeline como a sequência de etapas pela qual cada alteração do software passa, e enuncia as duas propriedades que estruturam a etapa: cada momento produz uma evidência, e cada momento tem uma condição de passagem. Conclui que a segurança vira um ciclo ao longo do desenvolvimento, e não uma verificação no fim ou uma reação a um incidente.

Percorre a tabela 20.2 usando o planejamento como exemplo: a atividade é a modelagem STRIDE, a evidência é a tabela com as onze ameaças e os casos de abuso, e a condição para continuar é cada ameaça estar ligada a um ativo concreto.

Apresenta as quatro condições que impedem a continuidade: teste de autorização reprovado, segredo encontrado no repositório, dependência com vulnerabilidade conhecida de severidade alta ou crítica, e achado de severidade alta na varredura dinâmica sem análise registrada. Detalha a quarta, explicando que nem todo achado de um scanner é verdadeiro positivo, e que por isso a condição não exige zerar o relatório, exige que ninguém publique com um achado relevante ignorado.

Passa ao repositório do sistema, mostrando a passagem do pipeline proposto para o pipeline em execução. Declara o uso de inteligência artificial na geração do código, apresenta as tecnologias, Next.js com TypeScript, SQLite com Prisma e sessão em JWT, e mostra que os controles de segurança foram implementados na ordem proposta na análise.

Mostra a integração contínua com os quatro jobs em execução: testes de segurança, verificação de segredo versionado, dependências vulneráveis e a varredura dinâmica com o ZAP, agora rodando contra o sistema do próprio grupo e não mais contra a aplicação de treino. Mostra os pull requests abertos pelo Dependabot e explica o ciclo completo: como existe integração contínua, dá para ver se a atualização proposta passou nos testes antes de aceitá-la.

Encerra sintetizando que aquele foi o processo percorrido durante a disciplina, e que o sistema apresentado foi implementado com base nesse processo.

### 21.4 Cobertura dos itens exigidos

| Item pedido para o vídeo | Onde aparece |
| ------------------------ | ------------ |
| O sistema escolhido | Bloco 1, 00:00 |
| Principais ameaças e casos de abuso | Bloco 2, 00:58 |
| Riscos prioritários | Bloco 3, 02:45 |
| Decisões de arquitetura | Bloco 4, 05:48 |
| Práticas de código seguro | Bloco 5, 06:13 |
| Principais resultados da verificação | Bloco 5, 06:57 |
| Regras de detecção | Bloco 6, 08:31 |
| Pipeline DevSecOps proposto | Bloco 7, 09:01 |
| O que o grupo aprendeu | Blocos 5 e 7, ver observação abaixo |

O último item não recebeu um trecho próprio, e aparece diluído no encerramento de dois blocos. No bloco 5, ao concluir que o resultado mais importante da varredura foi o que a ferramenta **não** encontrou, porque os riscos que dependem da regra de negócio não são visíveis para um scanner. No bloco 7, ao mostrar que o pipeline deixou de ser uma proposta escrita e passou a barrar entregas de verdade, e ao registrar que a ordem dos commits do sistema reproduz a ordem da análise.

### 21.5 Observações sobre a produção

O vídeo foi gravado em trechos separados, um por integrante, e depois montado em arquivo único. Na montagem foram removidos os silêncios longos entre as frases e as conversas de bastidor gravadas por engano no início e no fim de alguns trechos. O volume dos trechos foi nivelado, porque os microfones dos integrantes gravaram em níveis diferentes e a troca de apresentador produzia um salto audível.

A velocidade de reprodução foi ajustada ao longo do vídeo, entre 0,95x e 1,25x, para aproximar o ritmo de fala dos diferentes apresentadores. O ajuste é contínuo e as trocas de fator acontecem dentro das pausas, de modo que nenhuma palavra é cortada. Nenhum conteúdo foi acrescentado, reordenado ou regravado depois da montagem.
