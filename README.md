# front-end

Destiny
Algumas pessoas estão destinadas a se cruzar.

Aplicativo de relacionamento que une tecnologia e intenção para resgatar a magia do encontro verdadeiro.

Sobre o projeto

O Destiny é um aplicativo de relacionamento criado como projeto do curso de Front-end do SENAI. Em vez de oferecer um catálogo infinito de perfis, a proposta é valorizar a intenção por trás de cada conexão: conhecer a pessoa, entender seus interesses e promover encontros que façam sentido.

Este repositório contém o front-end do app, com todas as telas desenvolvidas em HTML, cobrindo desde o cadastro até as conversas entre os usuários.

Manifesto da marca
O cenário atual

Na indústria moderna de aplicativos de relacionamento, as conexões foram reduzidas a algoritmos frios, contagem de fotos e um catálogo superficial de opções infinitas. Isso gera ansiedade, efemeridade e a sensação contínua de desconexão entre as pessoas.

A solução Destiny

O Destiny nasce para resgatar a magia do encontro verdadeiro. Acreditamos que algumas pessoas estão destinadas a se cruzar. Unimos a tecnologia à intenção, guiados pela sabedoria do universo e pela força inquebrável dos laços predestinados.

Identidade visual
Os dois pilares
Pilar	Significado
Constelação Cygnus	A constelação do cisne no céu noturno. Representa a luz guia, a elegância cósmica e a orientação para quem busca um encontro autêntico.
O Fio Vermelho	Inspirado na lenda do Akai Ito, o fio invisível que une duas almas destinadas. Não importa o tempo ou a distância, ele se estica sem quebrar.
O logotipo oficial: a linha contínua

O logotipo do Destiny traz o cisne traçado em uma linha fluida e dourada. Ele traduz a graciosidade da constelação Cygnus e a permanência da nossa missão.

Os traços orgânicos ao redor da base remetem ao próprio fio do destino se entrelaçando, unindo arte, simbolismo e sofisticação visual.

Uso principal: o logotipo deve ser aplicado prioritariamente sobre fundos escuros (azul-marinho), para destacar o brilho dourado.

Funcionalidades
Cadastro guiado, passo a passo, para montar o perfil completo
Verificação de idade e aceite dos termos de serviço
Recuperação de dados de acesso
Feed de pessoas e busca de perfis
Sistema de match entre usuários
Mensagens e chat
Perfil pessoal e página de detalhes de outros usuários
Configurações da conta
Denúncia de usuários, para um ambiente mais seguro
Jornada do usuário
Chegada: o usuário conhece o app e escolhe criar uma conta ou entrar.
Cadastro: cria a conta, confirma a idade e aceita os termos.
Perfil: informa nome, idade, gênero, orientação sexual, interesses, localização e fotos.
Descoberta: explora o feed, busca perfis e vê os detalhes de cada pessoa.
Conexão: quando há interesse mútuo, acontece o match e a conversa começa.
Telas do app

O projeto possui 23 telas, organizadas em quatro grupos.

Entrada e cadastro
Tela	Arquivo
Página de entrada	index.html
Tela inicial	telainicial.html
Criar conta	criarconta.html
Esqueceu seus dados	esqueceuseusdados.html
Termos de serviço	termosdeservico.html
Verificação de idade	verificacaoidade.html
Montagem do perfil (onboarding)
Tela	Arquivo
Nome	nome.html
Idade	idade.html
Gênero	genero.html
Orientação sexual	orientacaosexual.html
Interesses	interesses.html
Localização	localizacao.html
Foto	foto.html
Foto de perfil	fotoPerfil.html
Navegação principal
Tela	Arquivo
Feed	feed.html
Buscar	buscar.html
Match	match.html
Detalhes do usuário	detalhesusuario.html
Meu perfil	meuperfil.html
Configurações	configuracoes.html
Denúncia	denuncia.html
Conversas
Tela	Arquivo
Mensagens	mensagens.html
Chat	chat.html
Tecnologias
HTML5: estrutura semântica de todas as telas

Nesta etapa foi desenvolvida apenas a estrutura das telas em HTML.

Estrutura do projeto
front-end/
└── Destiny/
    └── src/
        └── assets/
            ├── html/
            │   ├── index.html
            │   ├── telainicial.html
            │   ├── criarconta.html
            │   ├── esqueceuseusdados.html
            │   ├── termosdeservico.html
            │   ├── verificacaoidade.html
            │   ├── nome.html
            │   ├── idade.html
            │   ├── genero.html
            │   ├── orientacaosexual.html
            │   ├── interesses.html
            │   ├── localizacao.html
            │   ├── foto.html
            │   ├── fotoPerfil.html
            │   ├── feed.html
            │   ├── buscar.html
            │   ├── match.html
            │   ├── detalhesusuario.html
            │   ├── meuperfil.html
            │   ├── configuracoes.html
            │   ├── denuncia.html
            │   ├── mensagens.html
            │   └── chat.html
            └── images/
Objetivo

Criar a estrutura completa de um app de relacionamento, cobrindo todo o fluxo do usuário: cadastro, montagem do perfil, descoberta de pessoas, matches e conversas, além de recursos de segurança como verificação de idade e denúncia.
