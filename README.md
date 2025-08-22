# Projeto para aprender Images e Containers do Docker
- Este é um projeto simples em JavaScript para demonstrar os conceitos básicos do Docker. Ele serve como um guia de estudo pessoal sobre como  **containerizar uma aplicação** e gerenciar imagens e contêineres.
- **Problema:** "A aplicação funciona na minha máquina, mas não no servidor!"
- **Solução:** O Docker empacota a aplicação e todas as suas dependências em um único **contêiner** leve e isolado.

- Construir, Rodar e Transferir
- Local -> Server
- Soluciona o problema da aplicação nao "rodar" e outras maquinas no servidor
- Construir a Aplicação dentro de um container --> Fazer upload para o servidor
- Tudo que funciona na maquina local, irá funcionar no servidor

## CONTAINERS vs. VM (VIRTUAL MACHINE)
![Containers x VM](./assets/cont_vm.png)
- **Contêineres:** Compartilham o kernel do sistema operacional do host e consomem menos recursos.
- **VMs:** Incluem um sistema operacional completo para cada máquina, sendo mais pesadas.


## Como funciona o Docker
![Docker](./assets/docker-img.png)

## Principais Instruções do Dockerfile
Um **Dockerfile** é um arquivo de texto com instruções para construir uma **imagem Docker**.

### Principais Instruções:
- `FROM` --> node:12-alpine (aplicação) Set the baseImage to use for subsequent instructions. FROM must be the first instruction in a Dockerfile

- `WORKDIR` --> /app (diretorio raiz da aplicação) A instrução define o diretório de trabalho para qualquer RUN

- `COPY` --> Copiar arquivos e diretórios, algo local para a imagem
- `ADD` --> Adiciona arquivos e diretórios locais ou remotos.

- `RUN` --> Executa os comandos de compilação.
- `ENV` --> Informa onde está a api da aplicação - URL - Define variáveis de ambiente.
- `EXPOSE` --> Expoe o numero da porta - Descreve em quais portas seu aplicativo está rodando
- `CMD` --> Depois que a imagem for criada, ele vai executar o app - Especifica os comandos padrão

## Docker Image
    Uma imagem do Docker, ou imagem de contêiner, é um arquivo executável independente usado para criar um contêiner. Essa imagem de contêiner contém todas as bibliotecas, dependências e arquivos de que o contêiner precisa para ser executado. Uma imagem do Docker é compartilhável e portátil, então você pode implantar a mesma imagem em vários locais ao mesmo tempo, da mesma forma que um arquivo binário de software. 
![Docker Images](./assets/docker_img.jpeg)

### Testar a imagem criada - Comandos
--> `docker build -t <nome-da-sua-imagem> .` (cria a imagem)
-->  `docker images` (listar as imagens existentes)
--> docker run -it app sh (para rodar a imagem no Shell)
--> docker run -dp 3000:3000 app (roda a aplicação na porta 3000)

-- Docker uma cache para melhorar o desempenho
-- Utilizar as tags do docker para identificar versoes antigas e atuais da aplicação
- comandos:
- `docker image tag <nome-da-sua-imagem>:latest <nome-da-sua-imagem>:<nova-versao>` -> cria outra versao do app
- `docker login -u <seu-username>` --> fazer login com a conta docker hub

## Containers
Um **contêiner** é uma instância em execução de uma imagem.

### Comandos Essenciais
- docker run app:v1  --> docker run -d app:v1 (rodar um container com a imagem criada)
- docker run -d --name new_name app:v1
- Visualizar Logs --> docker logs [COMMANDS] <ID DA IMG>
- docker logs -f <id img> (seguir outputs)
- docker logs -n <id img> (numero de linhas dos logs)
- docker logs -t <id img> (timestamp)

### Mapeando Portas (Port Mapping)
- docker run -d -p 80:3000 --name teste2 app:v1 (redirecionamento de portas)

### Visualizar o que está dentro do container
- docker exec teste2 ls

### Iniciar e Parar os Containers
- docker stop teste2  (parar o container)
- docker start teste2 (rodar o container)

### Remover Containers
- docker rm -f teste (remove de maneira forçada)

### Criar volumes no container
- docker volume create app-dados
- docker volume inspect app-dados
- docker -d -p 3000:3000 --teste3 -v app-dados: /app/dados app:v1 ( adiciona o volume criado ao container)
### Copiar arquivos do host para o container 
- docker cp origem:/app/teste.txt (copia arquivo para o container)
- docker cp origem teste1:/app (do container para o host)




### Comandos docker
- docker ps -a (verifica os containers parados)