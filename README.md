# Laboratório AWS — Troubleshooting de Site atrás de Application Load Balancer

Projeto de aprendizado prático de **diagnóstico e correção de problemas** em uma aplicação web publicada atrás de um **Application Load Balancer (ALB)**. O laboratório parte de um cenário em que o site não responde pelo DNS do load balancer e envolve investigar a configuração de rede, listener, security groups e target group até restaurar o acesso e garantir **alta disponibilidade** entre duas instâncias EC2 em zonas de disponibilidade diferentes.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras e não reproduz texto protegido do material original. Nenhuma credencial, DNS real, ID de conta ou identificador sensível é publicado aqui.

## Objetivos

- Testar a acessibilidade do site pelo DNS do ALB e confirmar a falha inicial.
- Inspecionar a configuração do ALB, target group, security groups e instâncias EC2.
- Identificar e corrigir erros de configuração que impediam o roteamento do tráfego.
- Validar que o site volta a responder pelo DNS do balanceador.
- Garantir que a solução continue disponível quando uma das instâncias é interrompida.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **Application Load Balancer** | Ponto de entrada HTTP e distribuição de tráfego para alvos |
| **Listener** | Verificação de porta/protocolo de entrada no balanceador |
| **Target Group** | Registro de alvos, health checks e status `healthy/unhealthy` |
| **Security Groups** | Regras de entrada/saída entre internet, ALB e instâncias |
| **Amazon EC2** | Servidores web em sub-redes privadas (2 AZs) |
| **VPC / Sub-redes** | Sub-redes públicas para o ALB e privadas para as instâncias |
| **Alta disponibilidade** | Continuidade do serviço mesmo com falha de uma instância/AZ |
| **Troubleshooting** | Testar hipótese por hipótese (camada de rede, LB, alvo, aplicação) |

## Cenário

Uma aplicação web roda em duas instâncias EC2 em sub-redes privadas, atrás de um ALB exposto à internet. Ao tentar acessar o DNS do ALB, a página não carrega. O serviço web e os arquivos da aplicação estão corretos nas instâncias; o problema está na configuração da infraestrutura de entrega (balanceador/rede/alvos).

## Arquitetura

![Arquitetura do troubleshooting com Application Load Balancer](images/arquitetura-alb-troubleshooting.svg)

Fluxo esperado (após correção):

- O usuário acessa o **DNS do ALB** pela internet.
- O **Internet Gateway** permite a entrada na VPC.
- O **ALB** (sub-redes públicas, 2 AZs) recebe HTTP na porta configurada no listener.
- O security group do ALB permite tráfego HTTP da internet; o security group das instâncias permite tráfego vindo do ALB.
- O **Target Group** encaminha para instâncias **EC2** saudáveis nas sub-redes privadas.
- Se uma instância falha, o ALB mantém o atendimento pela instância saudável.

## Pré-requisitos

- Conta AWS com permissões para EC2, ELB, VPC e Security Groups.
- Conhecimento básico de VPC (sub-rede pública/privada), ALB e security groups.
- Ambiente do lab com VPC, ALB, target group e duas instâncias web já provisionados.

> Este lab foca em troubleshooting de configuração existente, não na criação do zero.

## Passo a passo (resumo da prática)

### 1) Confirmar o sintoma

1. Copiar o DNS do ALB (ex.: `xxxx.elb.<região>.amazonaws.com`).
2. Abrir no navegador.
3. Observar falha de conexão/timeout — confirmando que o problema é de acessibilidade pelo balanceador.

### 2) Inspecionar a configuração

Pontos verificados (em ordem lógica):

- **ALB / Listener:** o balanceador está ativo? Existe listener HTTP na porta esperada (80)? A regra encaminha para o target group correto?
- **Security Group do ALB:** permite entrada HTTP (80) a partir da origem necessária (internet para teste público)?
- **Security Group das instâncias:** permite entrada na porta do serviço web a partir do security group do ALB (não depender de IP fixo)?
- **Target Group:** as instâncias estão registradas? O protocolo/porta do target confere com o serviço web? O caminho de health check está correto?
- **Health status:** os alvos estão `healthy`? Se `unhealthy`, revisar porta, caminho de health check e security group.
- **Sub-redes/rotas:** ALB em sub-redes públicas com rota para Internet Gateway.

> Dica prática: tratar por camadas (DNS/LB → listener → SG → target group → health check → aplicação).

### 3) Aplicar correções

1. Ajustar a configuração incorreta identificada (listener/SG/registro/health check, conforme o caso).
2. Aguardar o target group atualizar o status de saúde.
3. Testar novamente o DNS do ALB no navegador.

Resultado esperado: a página do site carrega e exibe qual instância respondeu.

### 4) Validar alta disponibilidade

1. Confirmar que duas instâncias estão `healthy` no target group.
2. Interromper a instância que respondeu a primeira requisição.
3. Acessar novamente o DNS do ALB: o site deve continuar acessível pela segunda instância.
4. Iniciar a instância interrompida e aguardar voltar para `healthy`.
5. Atualizar a página algumas vezes e observar alternância entre as instâncias (balanceamento).

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Teste inicial | DNS do ALB não responde (sintoma confirmado) |
| Após correção | Página carrega pelo DNS do ALB |
| Targets | Instâncias registradas e `healthy` no target group |
| Falha de 1 instância | Site continua acessível pela instância restante |
| Recuperação | Instância reiniciada volta a `healthy` e recebe tráfego |

## Boas práticas

- Usar health check compatível com a aplicação (caminho/porta/status esperado).
- Permitir no SG da instância apenas a origem do ALB (princípio do menor privilégio).
- Distribuir alvos em pelo menos duas AZs para alta disponibilidade.
- Validar listener, regras e target group antes de depurar a aplicação.
- Habilitar access logs do ALB e métricas/alarms (5xx, unhealthy hosts, latency).
- Automatizar configuração (IaC) para reduzir erro manual.

## Limpeza

Em ambiente de laboratório gerenciado, os recursos são removidos ao final. Em conta própria:

1. Reverter alterações de teste e remover recursos criados.
2. Excluir ALB, target group e instâncias de teste.
3. Remover security groups e regras temporárias não utilizadas.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    └── arquitetura-alb-troubleshooting.svg
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

Referências conceituais consultadas: documentação oficial do Elastic Load Balancing / Application Load Balancer (AWS), disponível em https://docs.aws.amazon.com/elasticloadbalancing/.

---

**Data da atividade:** 29 de outubro de 2026.
