+++  
title = "Meus posts no blog da firma: edição 2026"  
date = 2026-12-08T17:00:00Z  
author = "Allyson Oliveira"  
tags = \["AWS", "setor público", "justiça", "migração", "modernização", "eproc", "SAPIENS", "Liferay"\]  
description = "Três posts que publiquei no blog da AWS Brasil em 2026, todos sobre sistemas da Justiça rodando na nuvem."  
+++

Salve salve família!

Faz um tempo que eu não atualizava por aqui a lista dos meus posts no blog da firma. Entre outubro e novembro de 2026 saíram três textos no blog da AWS Brasil, e os três têm uma coisa em comum: sistemas que fazem a Justiça brasileira funcionar no dia a dia.

Um eu escrevi sozinho, outro com um servidor do TST e o último com o meu brother Carlos Moraes. Confere aí:

* * *

### [PGE-PR inicia piloto do módulo judicial do SAPIENS na nuvem AWS](https://aws.amazon.com/pt/blogs/aws-brasil/pge-pr-inicia-piloto-do-modulo-judicial-do-sapiens-na-nuvem-aws/)

Publicado em 23 de outubro. Nesse post eu conto como a Procuradoria Geral do Estado do Paraná (PGE-PR) colocou na AWS o piloto do módulo judicial do SAPIENS, sistema criado e cedido pela Advocacia-Geral da União (AGU). O foco foi estabilizar a conexão com os tribunais e a sincronização de prazos e documentos, a ponto de permitir peticionamentos reais no TRF4.

O que eu mais gosto nesse caso é que o protagonismo foi da equipe técnica da própria PGE-PR. A infraestrutura foi orquestrada com infraestrutura como código, o que permite redimensionar o ambiente conforme o sistema cresce sem alterar o código-fonte principal do SAPIENS. A rede foi redesenhada para manter estável o tráfego com o Judiciário, e a iox.cloud apoiou a implementação e a migração.

### [Modernizando o portal do TST: do Liferay on-premises para uma arquitetura moderna na AWS](https://aws.amazon.com/pt/blogs/aws-brasil/modernizando-o-portal-do-tst-do-liferay-on-premises-para-uma-arquitetura-moderna-na-aws/)

Publicado em 26 de outubro, escrito com o Guilherme Souza Diniz, técnico judiciário do Tribunal Superior do Trabalho (TST). O portal rodava em Liferay sobre Oracle Linux 7, num ambiente virtualizado local, com provisionamento manual e qualquer pico de acesso dependendo de intervenção humana.

A diretriz foi reconstruir, e não só fazer lift-and-shift. Tem [Amazon CloudFront](https://aws.amazon.com/pt/cloudfront/) e [AWS WAF](https://aws.amazon.com/pt/waf/) na borda, [Amazon EC2](https://aws.amazon.com/pt/ec2/) com Auto Scaling, busca isolada num cluster Elasticsearch, [Amazon RDS for PostgreSQL](https://aws.amazon.com/pt/rds/postgresql/) em Multi-AZ, e tudo versionado em Terraform, com golden images feitas no Packer. Um detalhe que eu acho bem legal: o cluster do Liferay usava TCP Ping, com o IP de cada nó configurado na mão, e a equipe trocou por S3 Ping para os nós novos entrarem no cluster sozinhos.

### [Arquitetura de referência do eproc na AWS](https://aws.amazon.com/pt/blogs/aws-brasil/arquitetura-de-referencia-do-eproc-na-aws/)

Publicado em 18 de novembro, escrito com o meu brother Carlos Moraes. Esse é diferente dos outros dois: em vez de contar um caso, a gente propõe uma arquitetura de referência para o eproc, o sistema de processo judicial eletrônico desenvolvido pela Justiça Federal da 4ª Região e adotado por outros tribunais.

O ponto de partida foi a migração que o Tribunal de Justiça do Rio Grande do Sul (TJRS) apresentou no AWS re:Invent 2024: um banco MySQL de 10 TB, 388 milhões de documentos e três semanas de migração durante as enchentes. A partir disso, a gente desenha a aplicação em Amazon EC2 distribuída em três Zonas de Disponibilidade, o banco em [Amazon Aurora](https://aws.amazon.com/pt/rds/aurora/), os dados na região de São Paulo por causa da LGPD e das resoluções do CNJ, e discute backup, recuperação e como levar 184 TB de acervo para a nuvem. Spoiler: numa VPN a 1 Gbps contínuo, são cerca de 17 dias.

* * *

Escrever esses três me lembrou de uma coisa: os textos mais úteis são os que nascem do trabalho junto com quem opera o sistema. Valeu, Guilherme, Carlos e equipes da PGE-PR e do TST!

Se você trabalha com sistema judicial e está pensando em nuvem, me chama no [LinkedIn](https://www.linkedin.com/in/allysonoliveira) e conta qual desses temas você quer ver mais a fundo.
