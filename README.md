# Amazon Inspector na Prática: Detectando Vulnerabilidades

Este projeto tem como objetivo demonstrar, na prática, como utilizar o **Amazon Inspector** para identificar vulnerabilidades em recursos AWS, com foco em:

- Funções AWS Lambda com dependências Python vulneráveis
- Instâncias EC2 Ubuntu com pacotes do sistema operacional vulneráveis
- Correção das vulnerabilidades encontradas
- Exportação dos resultados do Inspector
- Entendimento básico sobre cobrança do serviço

![Objetivos](imagens/imagem.jpg)

---

## Objetivo do laboratório

O objetivo deste laboratório foi validar o funcionamento do **Amazon Inspector** em um ambiente AWS real, simulando cenários de vulnerabilidade em workloads diferentes.

Foram testados dois cenários principais:

1. **AWS Lambda Python**
   - Criação de uma função Lambda com uma biblioteca Python vulnerável.
   - Detecção da vulnerabilidade pelo Amazon Inspector.
   - Correção da biblioteca para uma versão segura.
   - Validação de que a vulnerabilidade deixou de ser detectada.

2. **EC2 Ubuntu**
   - Criação de uma instância Ubuntu.
   - Detecção de CVEs em pacotes do sistema operacional.
   - Atualização dos pacotes do sistema.
   - Validação da redução/correção dos achados.

---

## Serviços AWS utilizados

Durante o laboratório foram utilizados os seguintes serviços:

| Serviço | Finalidade |
|---|---|
| Amazon Inspector | Identificação de vulnerabilidades |
| AWS Lambda | Teste com função Python vulnerável |
| Amazon EC2 | Teste com instância Ubuntu |
| AWS Systems Manager | Gerenciamento e inventário da EC2 |
| IAM | Permissões para EC2, Lambda e Inspector |
| Amazon S3 | Armazenamento do relatório exportado |
| AWS KMS | Criptografia do relatório exportado |
| Amazon ECR | Entendimento da análise de imagens de container |

---

## O que é o Amazon Inspector?

O **Amazon Inspector** é um serviço da AWS para gerenciamento de vulnerabilidades.

Ele analisa automaticamente workloads na AWS e identifica possíveis riscos de segurança, como:

- CVEs em pacotes do sistema operacional
- Vulnerabilidades em dependências de aplicações
- Vulnerabilidades em imagens de container no ECR
- Problemas em funções Lambda
- Exposição de rede em instâncias EC2

O Inspector ajuda times de Cloud, Segurança, DevOps e SRE a identificar, priorizar e corrigir vulnerabilidades no ambiente.

---

## Recursos analisados pelo Inspector

Neste laboratório, foram analisados os seguintes recursos:

| Recurso | O que o Inspector analisa |
|---|---|
| EC2 | Pacotes do sistema operacional e bibliotecas instaladas |
| Lambda | Dependências, layers e código da função |
| ECR | Imagens de container |
| CI/CD | Artefatos e imagens, quando integrado ao pipeline |

---
## 📸 Fotos do Projeto

<p align="center">
  <img src="imagens/imagem(1).png" width="30%" />
  <img src="imagens/imagem(2).png" width="30%" />
  <img src="imagens/imagem(3).png" width="30%" />
</p>
<p align="center">
  <img src="imagens/imagem(4).png" width="30%" />
  <img src="imagens/imagem(5).png" width="30%" />
  <img src="imagens/imagem(6).png" width="30%" />
</p>
<p align="center">
  <img src="imagens/imagem(7).png" width="30%" />
  <img src="imagens/imagem(8).png" width="30%" />
</p>

---

## Ativação do Amazon Inspector

No console da AWS, o Amazon Inspector foi ativado para os seguintes tipos de verificação:

- EC2 scanning
- ECR scanning
- Lambda standard scanning
- Lambda code scanning

### Lambda Standard Scanning

Analisa pacotes, dependências e layers usados pela função Lambda.

### Lambda Code Scanning

Analisa o código da função Lambda em busca de possíveis problemas de segurança.

### EC2 Scanning

Analisa os pacotes instalados na instância EC2 e compara com bases de vulnerabilidades conhecidas.

### ECR Scanning

Analisa imagens de container armazenadas no Amazon ECR.

---

## Explicação do painel do Amazon Inspector

O painel do Amazon Inspector apresenta uma visão centralizada dos recursos analisados e dos achados encontrados.

### Summary / Resumo

Mostra a visão geral do ambiente, incluindo:

- Quantidade de recursos cobertos
- Quantidade de findings
- Severidade dos achados
- Recursos com maior risco

### Findings / Resultados

Lista todas as vulnerabilidades encontradas no ambiente.

É possível filtrar por:

- Severidade
- Tipo de recurso
- Nome do recurso
- Status
- Tipo de finding
- CVE

### By vulnerability / Por vulnerabilidade

Agrupa os achados por vulnerabilidade, como por exemplo uma CVE específica.

### By instance / Por instância

Mostra vulnerabilidades agrupadas por instância EC2.

### By Lambda function / Por função Lambda

Mostra vulnerabilidades encontradas em funções Lambda.

### By container image / Por imagem de container

Mostra vulnerabilidades encontradas em imagens Docker armazenadas no ECR.

---

## Teste com AWS Lambda Python

Para validar a análise de Lambda, foi criada uma função Lambda Python de teste.

A função foi empacotada em um arquivo `.zip` contendo:

- Código da função Lambda
- Arquivo `requirements.txt`
- Bibliotecas Python instaladas
- Dependências necessárias para execução

A biblioteca vulnerável usada no teste foi:

```txt
python-jwt==3.3.3
```

Essa versão foi usada propositalmente para gerar uma vulnerabilidade conhecida e validar se o Inspector conseguiria detectar o problema.

---

## Vulnerabilidades encontradas na EC2 Ubuntu

Após a criação da instância, o Inspector identificou diversas CVEs relacionadas a pacotes do sistema operacional.

Exemplos de pacotes que podem aparecer em findings:

```text
openssl
libssl
curl
systemd
linux-kernel
openssh
python3
```

Esses findings indicam que existem pacotes instalados com versões vulneráveis conhecidas.

Importante:

```text
Uma CVE crítica não significa necessariamente que a instância foi invadida.
Ela indica que existe uma vulnerabilidade conhecida que precisa ser avaliada e corrigida.
```

---

## Exportação dos resultados do Inspector

O Amazon Inspector permite exportar os findings em formato:

- CSV
- JSON

Para exportar os resultados, foi necessário configurar:

- Bucket S3 para armazenar o relatório.
- Chave KMS customer managed para criptografia.
- Permissões no bucket S3.
- Permissões na key policy do KMS.

### Exemplo de destino S3

```text
s3://<NOME_DO_BUCKET>/inspector/
```

### Requisitos para exportação

O bucket S3 e a chave KMS precisam estar na mesma região dos findings exportados.

Também é necessário permitir o serviço:

```text
inspector2.amazonaws.com
```

---

## Resumo do fluxo do laboratório

```text
Ativar Amazon Inspector
        ↓
Analisar painel e cobertura
        ↓
Criar Lambda Python com dependência vulnerável
        ↓
Gerar ZIP com biblioteca Python
        ↓
Inspector detecta CVE na Lambda
        ↓
Atualizar biblioteca para versão segura
        ↓
Inspector deixa de detectar a vulnerabilidade
        ↓
Criar EC2 Ubuntu
        ↓
Inspector detecta CVEs do sistema operacional
        ↓
Atualizar pacotes do Ubuntu
        ↓
Reduzir ou corrigir findings
        ↓
Exportar relatório para S3
```

---

## ▶️ Vídeo do Projeto

Youtube: https://youtu.be/PWbtdrejCOc

Linkedin: https://www.linkedin.com/in/luiz-inhesta-341b4b311/

---

## Autor

Projeto criado para estudo prático de segurança em ambientes AWS, com foco em Amazon Inspector, gestão de vulnerabilidades, Lambda, EC2 e boas práticas de correção.
