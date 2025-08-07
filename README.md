# Pipeline de CI/CD para uma Aplicação Flask em Docker

## Descrição do Projeto

Este projeto demonstra um pipeline de Integração Contínua e Entrega Contínua (CI/CD) para uma aplicação web simples, desenvolvida com o framework Flask em Python. A aplicação é empacotada em uma imagem Docker, que é então construída e executada em um ambiente simulado de servidor na nuvem.

O objetivo do pipeline é automatizar as seguintes etapas:

1.  **Construção da Imagem:** A partir do `Dockerfile`, é criada uma imagem Docker da aplicação.
2.  **Execução em Servidor:** A imagem é iniciada como um container Docker, tornando a aplicação acessível.

Este processo garante que cada alteração no código seja automaticamente testada e preparada para ser implantada, agilizando o ciclo de desenvolvimento.

## Como Executar Manualmente (Docker)

Para construir a imagem e rodar o container localmente, use os seguintes comandos:

**1. Construir a imagem:**
```bash
docker build -t my-app-image:latest .