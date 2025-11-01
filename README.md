# Desafio AWS - Tarefas automatizadas com Lambda Function e S3

**Programa:** Code Girls 2025 - Digital Innovation One (DIO)
<br>
**Autora:** Mariana Westenberger Bianco 
<br>
**Projeto:** Módulo 11

## Sumário 

- [Descrição do Desafio](#descrição-do-desafio)
- [Objetivos](#objetivos)
1. [Entendendo o fluxo do projeto](#entendendo-o-fluxo-do-projeto)

2. [Conceitos Fundamentais](#conceitos-fundamentais)

3. [Fluxo do Projeto](#fluxo-do-projeto)

4. [Componentes AWS Utilizados](#componentes-aws-utilizados)

5. [Ambiente Local com LocalStack](#ambiente-local-com-localstack)

- [O que é LocalStack?](#o-que-é-localstack)
- [Vantagens do LocalStack](#vantagens-do-localstack)
- [Instalação e Configuração](#instalação-e-configuração)

6. [Criação dos Recursos no Ambiente Local](#criação-dos-recursos-no-ambiente-local)

7. [Processo de Upload e Processamento](#processo-de-upload-e-processamento)

8. [Código para Gerar Dados de Teste](#código-para-gerar-dados-de-teste-gerar_dadospy)

9. [Exemplo de Lambda Function](#exemplo-de-lambda-function-lambda_functionpy)

10. [Ferramentas Auxiliares](#ferramentas-auxiliares)

11. [Integração Lambda com API Gateway](#integração-lambda-com-api-gateway)

12. [Referências](#referências)

13. [Conclusão](#conclusão)



<br>

### Descrição do Desafio

Este desafio tem como objetivo aplicar os conhecimentos adquiridos sobre automação de tarefas na AWS, utilizando AWS Lambda e Amazon S3 em um ambiente local simulado com LocalStack. Além da execução prática, é fundamental documentar todo o processo.

<br>

### Objetivos 

- Aplicar conceitos de serviços serverless (Lambda) e armazenamento de objetos (S3) da AWS em um cenário prático.
  
- Utlizar uma LocalStack.
  
- Documentar claramente os passos e decisões técnicas adotadas.

<br>

### Entendendo o fluxo do projeto

Este projeto simula o fluxo de upload de arquivos para um bucket S3, que aciona uma função Lambda para processar o conteúdo e gravar dados extraídos em uma tabela DynamoDB. Além disso, a arquitetura contempla a exposição dos dados via API Gateway, formando um pipeline completo de ingestão, processamento e consulta.

<br>

### Conceitos Fundamentais

**Amazon S3**

- Serviço de armazenamento em nuvem da AWS, ideal para guardar qualquer tipo de arquivo (vídeos, imagens, documentos, etc.).

- Oferece alta durabilidade, disponibilidade, escalabilidade e segurança.

<br>

**AWS Lambda**

- Serviço de computação serverless que executa código em resposta a eventos, eliminando a necessidade de gerenciar servidores.

- Escala automaticamente conforme a demanda e é custo-eficiente.

<br>

### Fluxo do Projeto

![fluxo](./public/imagens/fluxo.png)

<br>

1. Usuário faz upload de um arquivo (ex utilizdo: JSON com dados de nota fiscal) em um bucket S3.

2. O evento de upload no S3 dispara uma Lambda Function escrita em Python.

3. A Lambda processa o arquivo, extrai os dados e grava em uma tabela DynamoDB.

4. Uma outra Lambda consulta o DynamoDB e expõe os dados via API Gateway (opcional).

<br>

### Componentes AWS Utilizados

Serviços: 

- **Amazon S3**: Armazenamento dos arquivos de entrada.
- **AWS Lambda**:Processamento dos arquivos e inserção no DynamoDB.
- **Amazon DynamoDB**:Banco de dados NoSQL para armazenar os dados.
- **IAM**:Gerenciamento de permissões para Lambda e outros
- **API Gateway (opcional)**:Exposição dos dados via API RESTful.

<br>

### Ambiente Local com LocalStack

#### **O que é LocalStack?**

LocalStack é um projeto open-source que simula serviços da AWS localmente, permitindo desenvolvimento e testes sem consumir recursos ou custos na nuvem real.

<br>

#### **Vantagens do LocalStack**

- Desenvolvimento local rápido e econômico.

- Testes automatizados e integração contínua facilitada.

- Suporte a diversos serviços AWS: Lambda, S3, DynamoDB, API Gateway, etc.

<br>

#### **Instalação e Configuração**

- Baixe e instale o LocalStack: https://docs.localstack.cloud/overview

- Para rodar via Docker:

```
docker run -d --name localstack -p 4566:4566 -p 4571:4571 -e SERVICES=all -e DEBUG=1 -v /var/run/docker.sock:/var/run/docker.sock localstack/localstack
```

<br>

- Confirme a instalação:

![versao](./public/imagens/versao.png)

<br>

- Ao inicializar com "Localstack start" aparecerá esta tela:

![validação](./public/imagens/validação.png)

<br>

- Instale AWS CLI e configure credenciais para o ambiente local:

```
aws configure
# AWS_ACCESS_KEY_ID=
# AWS_SECRET_ACCESS_KEY=
# AWS_DEFAULT_REGION=
# AWS_DEFAULT_OUTPUT=
```

<br>

- Ao entrar no console do LocalStack aparecerá o ambiente pronto para uso com o status "running":

![running](./public/imagens/running.png)

<br>

- Caso solicitem algum token para criação de algum recurso, navegue até settings --> Auth Tokens 

![tokens](./public/imagens/token.png)

<br>

### Criação dos Recursos no Ambiente Local

**Ao criar um recurso, será possível visualizar no console do LocalStack.**

<br>

#### 1. Criar Bucket S3

```
awslocal s3api create-bucket --bucket notas-fiscais-upload

awslocal s3api list-buckets (vai listar os buckets)
```

<br>

#### 2. Criar Tabela DynamoDB

```
awslocal dynamodb create-table --table-name NotasFiscais \
--attribute-definitions AttributeName=id,AttributeType=S \
--key-schema AttributeName=id,KeyType=HASH \
--provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5

```

#### 3. Criar Função Lambda

```
awslocal lambda create-function \
--function-name ProcessarNotasFiscais \
--runtime python3.9 \
--role arn:aws:iam::000000000000:role/lambda-role \
--handler lambda_function.lambda_handler \
--zip-file fileb://grava_db.zip
```

<br>

#### 4. Configurar Trigger no Bucket S3 para Lambda

Configure o evento no bucket para disparar a função Lambda sempre que um arquivo for enviado.

<br>

### Processo de Upload e Processamento

Um arquivo JSON contendo dados fictícios de nota fiscal é gerado (por exemplo, via script gerar_dados.py).

O arquivo é enviado para o bucket S3:

```
awslocal s3 cp notas_fiscais.json s3://notas-fiscais-upload/notas_fiscais.json
```
O evento no S3 dispara a Lambda que processa o arquivo e grava no DynamoDB

<br>

### Código para Gerar Dados de Teste (gerar_dados.py)

Este script gera um arquivo JSON com notas fiscais fictícias para upload no S3.

```
import json
import uuid
import random
from datetime import datetime, timedelta

def gerar_notas_fiscais(qtd=5):
    notas = []
    for _ in range(qtd):
        nota = {
            "id": str(uuid.uuid4()),
            "numero": random.randint(1000, 9999),
            "cliente": f"Cliente_{random.randint(1, 100)}",
            "valor": round(random.uniform(100, 1000), 2),
            "data": (datetime.now() - timedelta(days=random.randint(0, 30))).strftime("%Y-%m-%d")
        }
        notas.append(nota)
    return notas

if __name__ == "__main__":
    notas_fiscais = gerar_notas_fiscais(10)  # Gera 10 notas
    with open("notas_fiscais.json", "w") as f:
        json.dump(notas_fiscais, f, indent=4)
    print("Arquivo 'notas_fiscais.json' gerado com sucesso!")

```

Para executar:

```
python gerar_dados.py
```

<br>

### Exemplo de Lambda Function (lambda_function.py)

Função Lambda que será acionada ao upload do arquivo JSON no S3, para processar e inserir os dados no DynamoDB.

```
import json
import boto3
import os

s3 = boto3.client('s3')
dynamodb = boto3.resource('dynamodb')

TABLE_NAME = os.environ.get('DYNAMODB_TABLE', 'NotasFiscais')

def lambda_handler(event, context):
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = event['Records'][0]['s3']['object']['key']

    response = s3.get_object(Bucket=bucket, Key=key)
    content = response['Body'].read().decode('utf-8')
    notas = json.loads(content)

    table = dynamodb.Table(TABLE_NAME)

    for nota in notas:
        table.put_item(Item=nota)

    return {
        'statusCode': 200,
        'body': json.dumps(f'{len(notas)} itens inseridos na tabela {TABLE_NAME}')
    }

```

<br>

### Ferramentas Auxiliares

- **NoSQL Workbench for DynamoDB:** ferramenta para consultar e manipular tabelas DynamoDB localmente.

- Acesso configurado para a porta 4566, onde o LocalStack expõe os serviços.

<br>

### Integração Lambda com API Gateway 

- Criação de uma Lambda que consulta o DynamoDB e expõe os dados via API RESTful.

- Permite acesso programático aos dados processados por meio de chamadas HTTP.

<br>


### Referências

- Documentação AWS Lambda

- Documentação Amazon S3

- Documentação DynamoDB

- LocalStack Documentation

- AWS CLI Documentation

- Aulas DIO — Code Girls AWS

<br>

### Conclusão

Com este desafio foi possível:

-  aplicar os conceitos de arquitetura serverless com Lambda e S3.

- A utilização do LocalStack facilitou o desenvolvimento local, sem custo e com agilidade.

- A integração entre serviços AWS simula um cenário real de processamento de dados automatizado.

<br>



