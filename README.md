# Simple List App - Fundamentos de Docker

Este projeto é uma aplicação simples de lista, desenvolvida como o primeiro exercício prático no curso **Docker Completo** do Professor **Andre Iacono**. O objetivo principal foi aplicar os conceitos fundamentais de containerização em uma aplicação single-container.

## 🧠 O que eu aprendi neste módulo
Neste estágio inicial, foquei nos pilares do Docker:
- **Imagens vs Containers:** Entendi que a imagem é o "projeto" (blueprint) e o container é a instância em execução.
- **Docker Building:** Criação de uma imagem personalizada a partir de um `Dockerfile`.
- **Camadas de Imagem:** Como o Docker utiliza cache para otimizar o build.
- **Exposição de Portas:** Como mapear uma porta do meu computador (host) para a porta interna do container.
- **Interatividade:** Como rodar containers no modo interativo para testar comandos internos.

## 🛠️ Comandos Praticados

### 1. Construindo a Imagem
Para transformar o código da aplicação em uma imagem Docker, utilizei:
```bash
docker build -t meu-usuario/lista-app .
```
*O ponto `.` indica que o Dockerfile está na pasta atual.*

### 2. Executando o Container
Para rodar a aplicação baseada na imagem criada:
```bash
docker run -p 8080:3000 meu-usuario/lista-app
```
*Aqui, mapeamos a porta 8080 do PC para a 3000 do container.*

### 3. Gerenciamento Básico
- **Listar imagens:** `docker images`
- **Listar containers ativos:** `docker ps`
- **Parar um container:** `docker stop <container_id>`
- **Remover container:** `docker rm <container_id>`

## 🚀 Tecnologias Utilizadas
- **Docker** (Engine & CLI)
- **Node.js / Python** (Dependendo da versão da aula seguida no curso)

---
Projeto de aprendizado prático sob orientação de Andre Iacono.
