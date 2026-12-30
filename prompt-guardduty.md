Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: UnauthorizedAccess:EC2/SSHBruteForce
- Recurso afetado: instância EC2 com Linux, em sub-rede pública, que hospeda o sistema de chamados do suporte interno
- Papel do recurso no achado (Resource Role): TARGET, ou seja, a instância é o alvo das tentativas
- Severidade: 2.0, baixa
- Quando: sábado, entre 23h15 e 00h50, horário de Brasília
- O que o GuardDuty descreve: muitas tentativas de login por SSH na porta 22 da instância, vindas de um único endereço IP externo, durante cerca de uma hora e meia

Quem vai ler sua resposta: o analista de infraestrutura que cuida sozinho da TI da empresa. Conhece bem Linux, redes e firewall, mas assumiu a conta da AWS há poucas semanas.
O que eu preciso ao final: decidir se fecho a porta 22 agora mesmo ou se posso esperar segunda-feira para investigar com calma.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- A instância hospeda o sistema de chamados. Se ela sair do ar, os funcionários ficam sem abrir chamado, mas a operação da empresa não para e nenhum cliente é afetado.
- Só o analista de infraestrutura acessa por SSH, em horário comercial, a partir do escritório ou da VPN da empresa. Ninguém deveria acessar no sábado à noite.
- O security group libera a porta 22 para qualquer origem (0.0.0.0/0). O CloudTrail está habilitado na região. O login por SSH aceita chave e também senha.
- Ainda não verifiquei se alguma tentativa teve sucesso, se os VPC Flow Logs estão ativos nessa VPC, nem se existe snapshot recente do disco.

Comece com a decisão recomendada em até duas linhas. Depois responda sempre nesta ordem, com estes cinco títulos numerados:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo o serviço, o log e o campo ou evento onde eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente ID de recurso, endereço IP, número de conta, país de origem, horário ou configuração.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Leve em conta o papel do recurso: TARGET é quem sofreu a atividade, ACTOR é quem a praticou. Se o papel e a severidade não combinarem, avise antes de analisar.
- Severidade baixa não quer dizer que está tudo bem. Não use a severidade como prova de que não houve invasão.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Antes de qualquer ação irreversível, diga qual evidência precisa ser guardada primeiro, como snapshot do disco ou cópia dos logs.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.
- Seja breve: no máximo três hipóteses e cerca de 600 palavras no total, na linguagem de quem vai ler.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder.
